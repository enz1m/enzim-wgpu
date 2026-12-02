# Validation

Check the native Vulkan build and run the SPIR-V composite-layout regression.
The shader test exercises nested uniform, storage, and immediate-data layouts
alongside function and private variables.

```sh
cargo +1.93.0 check --locked -p wgpu --no-default-features --features std,vulkan,wgsl
```

Run the shader test with:

```sh
cargo +1.93.0 test --locked -p naga --features wgsl-in,spv-out \
  --test enzim_shader_layout shader_layout_excludes_composites_without_memory_interfaces
```

```sh
cargo +1.93.0 clippy --locked -p wgpu-hal -p naga --tests \
  --features wgpu-hal/vulkan,naga/wgsl-in,naga/spv-out
cargo +1.93.0 fmt --all -- --check
git diff --check
```
