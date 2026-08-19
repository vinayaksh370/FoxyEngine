# FoxyEngine

A C++20 Vulkan rendering engine built from scratch using vk-hpp RAII bindings and NVRHI abstraction. Learning graphics programming the right way: understand the API, then let the tools do what they're good at.

**Why vk-hpp RAII + NVRHI?** Because manual Vulkan is a synchronization nightmare. RAII handles resource cleanup automatically, NVRHI abstracts away the boilerplate for pipelines/buffers/textures, and you keep the parts that matter: architecture, debugging, shipping.

## What's Built

**Vulkan core pipeline** — instance, physical device, logical device, surface, swapchain. All the synchronization primitives: semaphores, fences, frame-latency waitable pattern for tear-free rendering. Swap chain recreation on resize, proper per-frame sync.

**Layer system** — modular rendering architecture. Each layer owns its own NVRHI command list; compose rendering passes without fighting global state. Lets you reason about what renders when.

**Events system** — decoupled event dispatch. Input, window events, custom signals all flow through a unified handler. No tight coupling between systems.

**Logging** — spdlog integrated into vendor. Structured logging throughout the engine so you can trace what's happening without printf debugging. Multi-level logging (trace, debug, info, warn, error).

**Graphics abstraction** — Vulkan device hands off to NVRHI for pipelines, buffers, textures, draws. You own the hard part (device lifecycle, synchronization, architecture). NVRHI owns the repetitive part (shader compilation, resource binding, command recording).

## Stack

- **Graphics API**: Vulkan 1.3 with vk-hpp RAII
- **Abstraction layer**: NVRHI
- **Shaders**: Slang → SPIR-V
- **Logging**: spdlog
- **UI**: Dear ImGui
- **Architecture**: Walnut (Core/App split) + Donut + Kohi Engine patterns

## Building

```bash
cmake -B build -S .
cmake --build build
```

## Project Structure

```
FoxyEngineWorkspace/
├── Foxy/          # the engine (static library)
├── FoxyApp/       # runnable executable that uses Foxy
├── vendor/        # glfw, glm, imgui.cmake
└── nvrhi/         # third-party NVRHI library
```

## Building

```bash
cmake -B build -S .
cmake --build build
```

## Status

Going to implement buffers and rice the rendering part of the engine
