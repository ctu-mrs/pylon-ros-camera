cmake_minimum_required(VERSION 3.27)

project(pylon_ros2_camera_wrapper)

if(POLICY CMP0144)
	cmake_policy(SET CMP0144 NEW)
	set(CMAKE_POLICY_DEFAULT_CMP0144 NEW)
endif()

# Default to C99
if(NOT CMAKE_C_STANDARD)
  set(CMAKE_C_STANDARD 99)
endif()

# Default to C++14
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 14)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# if CMAKE_BUILD_TYPE is not specified, take 'Release' as default
IF(NOT CMAKE_BUILD_TYPE)
   SET(CMAKE_BUILD_TYPE Release)
ENDIF(NOT CMAKE_BUILD_TYPE)

if(CMAKE_BUILD_TYPE MATCHES Release)
   #message(" * Release Mode")
   add_compile_options(-Wno-deprecated-declarations)
endif()

if(CMAKE_BUILD_TYPE MATCHES RelWithDebInfo)
   #message(" * Release with Debug Info Mode")
   add_compile_options(-Wno-deprecated-declarations)
endif()

if(CMAKE_BUILD_TYPE MATCHES Debug)
   message(" * Debug Mode")
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_components REQUIRED)
find_package(rcutils REQUIRED)
# Ubuntu 26.04's VTK links VTK::jsoncpp to JsonCpp::JsonCpp without defining it, load jsoncpp's
# own CMake config (which defines JsonCpp::JsonCpp) before PCL pulls in VTK
find_package(jsoncpp QUIET)

set(_pylon_ros2_camera_wrapper_had_flann_root FALSE)
set(_pylon_ros2_camera_wrapper_had_flann_root_cache FALSE)
if(DEFINED FLANN_ROOT)
	set(_pylon_ros2_camera_wrapper_had_flann_root TRUE)
	set(_pylon_ros2_camera_wrapper_flann_root "${FLANN_ROOT}")
	unset(FLANN_ROOT)
endif()
if(DEFINED CACHE{FLANN_ROOT})
	set(_pylon_ros2_camera_wrapper_had_flann_root_cache TRUE)
	set(_pylon_ros2_camera_wrapper_flann_root_cache "$CACHE{FLANN_ROOT}")
	unset(FLANN_ROOT CACHE)
endif()
find_package(pylon_ros2_camera_component REQUIRED)
if(_pylon_ros2_camera_wrapper_had_flann_root)
	set(FLANN_ROOT "${_pylon_ros2_camera_wrapper_flann_root}")
	unset(_pylon_ros2_camera_wrapper_flann_root)
endif()
if(_pylon_ros2_camera_wrapper_had_flann_root_cache)
	set(FLANN_ROOT "${_pylon_ros2_camera_wrapper_flann_root_cache}" CACHE PATH "" FORCE)
	unset(_pylon_ros2_camera_wrapper_flann_root_cache)
endif()
unset(_pylon_ros2_camera_wrapper_had_flann_root)
unset(_pylon_ros2_camera_wrapper_had_flann_root_cache)
find_package(cv_bridge REQUIRED)
find_package(image_geometry REQUIRED)
find_package(Boost REQUIRED COMPONENTS date_time)

set(CAMERA_WRAPPER_DEPENDENCIES
	rclcpp
	rclcpp_components
	rcutils
	pylon_ros2_camera_component
	cv_bridge
	image_geometry
)

# we need to add these two checks to use the correct headers
if(cv_bridge_VERSION VERSION_GREATER_EQUAL 3.3.0)
    add_compile_definitions(cv_bridge_HPP)
endif()

if(image_geometry_VERSION VERSION_GREATER_EQUAL 3.3.0)
    add_compile_definitions(image_geometry_HPP)
endif()

add_executable(${PROJECT_NAME}
	${CMAKE_CURRENT_SOURCE_DIR}/src/${PROJECT_NAME}.cpp
)

target_link_libraries(${PROJECT_NAME}
	rclcpp::rclcpp
	rclcpp_components::component
	rcutils::rcutils
	${pylon_ros2_camera_component_LIBRARIES}
	cv_bridge::cv_bridge
	image_geometry::image_geometry
)
target_include_directories(${PROJECT_NAME} PRIVATE
	${pylon_ros2_camera_component_INCLUDE_DIRS}
)

### test

add_library(action_client_test_grab_images SHARED
	${CMAKE_CURRENT_SOURCE_DIR}/test/test_grab_images_action_client.cpp
)

target_compile_definitions(action_client_test_grab_images
  PRIVATE "TEST_GRAB_IMAGES_ACTION_CLIENT_BUILDING_DLL")

target_link_libraries(action_client_test_grab_images
	rclcpp::rclcpp
	rclcpp_components::component
	rcutils::rcutils
	${pylon_ros2_camera_component_LIBRARIES}
	cv_bridge::cv_bridge
	image_geometry::image_geometry
)
target_include_directories(action_client_test_grab_images PRIVATE
	${pylon_ros2_camera_component_INCLUDE_DIRS}
)

rclcpp_components_register_node(action_client_test_grab_images
	PLUGIN "pylon_ros2_camera::TestGrabImagesActionClient" 
	EXECUTABLE test_grab_image_action_client
)

add_library(action_client_test_grab_blaze_data SHARED
	${CMAKE_CURRENT_SOURCE_DIR}/test/test_grab_blaze_data_action_client.cpp
)

target_compile_definitions(action_client_test_grab_blaze_data
  PRIVATE "TEST_GRAB_BLAZE_DATA_ACTION_CLIENT_BUILDING_DLL")

target_link_libraries(action_client_test_grab_blaze_data
	rclcpp::rclcpp
	rclcpp_components::component
	rcutils::rcutils
	${pylon_ros2_camera_component_LIBRARIES}
	cv_bridge::cv_bridge
	image_geometry::image_geometry
)
target_include_directories(action_client_test_grab_blaze_data PRIVATE
	${pylon_ros2_camera_component_INCLUDE_DIRS}
)

rclcpp_components_register_node(action_client_test_grab_blaze_data
	PLUGIN "pylon_ros2_camera::TestGrabBlazeDataActionClient" 
	EXECUTABLE test_grab_blaze_data_action_client
)

### installation

install(TARGETS
			${PROJECT_NAME}
			action_client_test_grab_images
			action_client_test_grab_blaze_data
	ARCHIVE DESTINATION lib
	LIBRARY DESTINATION lib
	RUNTIME DESTINATION lib/${PROJECT_NAME}
)

install(DIRECTORY config
		DESTINATION share/${PROJECT_NAME}
)

install(DIRECTORY launch
		DESTINATION share/${PROJECT_NAME}
)

ament_package()
