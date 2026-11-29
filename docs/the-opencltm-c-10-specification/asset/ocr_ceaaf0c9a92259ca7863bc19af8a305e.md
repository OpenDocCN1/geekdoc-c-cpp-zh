```
```cpp
#include <opencl_image>
#include <opencl_work_item>
using namespace cl;

sampler s = make_sampler<addressing_mode::clamp,
                        normalized_coordinates::unnormalized,
                        filtering_mode::nearest>();

kernel void foo(image2d<float4, image_access::sample> img) {
    int2 coord;
    coord.x = get_global_id(0);
    coord.y = get_global_id(1);

    float4 val = img.sample(s, coord);
}
```
```

# Example 5

The example how to use an image object with sampler declared at non-program scope.

```
```cpp
#include <opencl_image>
#include <opencl_work_item>
using namespace cl;

kernel void foo(image2d<float4, image_access::sample> img) {
    int2 coord;
    coord.x = get_global_id(0);
    coord.y = get_global_id(1);

    static sampler s = make_sampler<addressing_mode::clamp,
                                    normalized_coordinates::unnormalized,
                                    filtering_mode::nearest>();

    float4 val = img.sample(s, coord);
}
```
```

# 3.12. Pipes Library

Header `<opencl_pipe>` defines `pipe` and `pipe_storage` template classes. `pipe` and `pipe_storage` can be used as a communication channel between kernels. `pipe`, `reservation` and `pipe_storage` template classes follow all the rules for marker types as specified in the *Marker Types* section.

# 3.12.1. Pipe Host Type

The below describes the OpenCL pipe data type and the corresponding data type available to the application: