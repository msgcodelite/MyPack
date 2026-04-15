# 配置和生成
## 单配置
cmake -S . -B build
cmake -B build-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake -B build-release -G Ninja -DCMAKE_BUILD_TYPE=Release

## 多配置
cmake -B build -G "Ninja Multi-Config"

# 构建
## 单配置
cmake --build build
## 多配置
cmake --build build --config Debug
cmake --build build --config Release

cmake --install build --config Release --prefix ../My3rdParty/MyPack
cpack --config build/CPackConfig.cmake -B ../MyInstall/MyPack