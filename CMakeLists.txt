cmake_minimum_required(VERSION 3.18)
project(MinecraftLegacyRePort VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Target platforms: Android ARM64 (Mali / Snapdragon) & Real PS3 / PC Legacy
option(BUILD_ANDROID "Build native Android APK (No Google Play Services)" ON)

message(STATUS "Configuring Minecraft-Legacy-RePort for ARM64 & Legacy Console...")
