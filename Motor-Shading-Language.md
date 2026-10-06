# Motor Shading Language

MSL is Motor's shader description and source-replacement layer. It lets an
application describe shader stages, variables and bindings once, then generate
the shading language used by a backend. Here, MSL means **Motor Shading Language**,
not Apple's Metal Shading Language.

Reviewed against Motor `072952a` on 2026-10-06. This page describes the inspected
implementation, not planned technique/pass extensions. Examples are usage
fragments checked against source and existing samples, not standalone applications
or a new cross-backend conformance test. On 2026-10-06 the camera-binding and
vertex-pulling notes were extended using the local `1624355`-based working tree
and the GL4/D3D11 AI-suite examples. See [Testing and Performance](Testing-and-Performance)
for what was actually exercised.

## Where MSL fits

```text
MSL source: configs and libraries
    -> parser
    -> MSL symbol database
    -> dependency resolver
    -> GLSL / HLSL source generator
    -> backend shader compiler and graphics resources
```

The source tree contains GLSL 4, HLSL 5 and ESSL 3 generators. Generator presence
does not by itself guarantee equivalent feature coverage or a currently tested
backend. GL4 and D3D11 are the main paths discussed here.

MSL is not a complete material system or render scheduler. Framebuffers, render
states, pass order and resource lifetimes belong to the [Graphics System](Graphics-System).
The [Scene Graph](Scene-Graph) can supply camera, transform and light values using
the bindings declared in MSL.

## A small shader

```glsl
config colored_mesh
{
    vertex_shader
    {
        in vec3_t pos : position ;
        out vec4_t pos : position ;

        mat4_t u_world : world ;
        mat4_t u_view : view ;
        mat4_t u_proj : projection ;

        void main()
        {
            out.pos = u_proj * u_view * u_world * vec4_t( in.pos, 1.0 ) ;
        }
    }

    pixel_shader
    {
        out vec4_t color : color ;
        vec4_t base_color( 0.2, 0.6, 0.9, 1.0 ) ;

        void main()
        {
            out.color = base_color ;
        }
    }
}
```

`config` groups shader stages under a name. `in` and `out` declare stage
interfaces; shader code accesses them through `in.name` and `out.name`.
Stage-level variables without an input/output qualifier, such as `base_color`
and `u_world`, are application-supplied shader variables. Variables declared
inside a function are local computations.

Motor uses column-vector expressions at the MSL interface: `projection * view *
world * position`. The generators handle target-language multiplication details.
Do not reverse this expression manually for HLSL. Camera orientation, clip-space
depth conventions and projection construction are separate concerns.

## Stage inputs and outputs

For vertex inputs, the binding after `:` matches the geometry's vertex attribute,
not the spelling of the C++ vertex struct member. For example:

```cpp
auto vb = motor::graphics::vertex_buffer_t()
    .add_layout_element( motor::graphics::vertex_attribute::position,
        motor::graphics::type::tfloat, motor::graphics::type_struct::vec3 ) ;
```

This corresponds to `in vec3_t pos : position`. The application must still fill
the vertex buffer and link compatible geometry. An absent attribute is not
automatically synthesized by declaring it in the shader.

To pass texture coordinates from vertex to pixel stage, use matching interfaces:

```glsl
// Vertex stage declarations:
in vec2_t uv : texcoord0 ;
out vec2_t uv : texcoord0 ;
// Inside its main():
out.uv = in.uv ;

// Pixel stage declaration:
in vec2_t uv : texcoord0 ;
```

The parser/generators also support geometry-stage descriptions, including
`emit_vertex()` and `end_primitive()`. Geometry and streamout features require
the corresponding backend support and resource setup; a config is not limited
conceptually to a vertex/pixel pair.

## Names and semantic bindings

### Example: vertex colors and an offset

This example connects a C++ vertex layout to a matching MSL vertex shader.
The four vertices describe a quad; an index buffer and draw setup are still
needed to render it as triangles.

```cpp
struct vertex
{
    motor::math::vec4f_t pos ;
    motor::math::vec4f_t col ;
} ;

auto vb = motor::graphics::vertex_buffer_t()
    .add_layout_element( motor::graphics::vertex_attribute::position,
        motor::graphics::type::tfloat, motor::graphics::type_struct::vec4 )
    .add_layout_element( motor::graphics::vertex_attribute::color0,
        motor::graphics::type::tfloat, motor::graphics::type_struct::vec4 )
    .resize( 4 )
    .update<vertex>( []( vertex * array, size_t const )
    {
        array[0].pos = motor::math::vec4f_t( -0.5f, -0.5f, 0.0f, 1.0f ) ;
        array[1].pos = motor::math::vec4f_t( -0.5f, +0.5f, 0.0f, 1.0f ) ;
        array[2].pos = motor::math::vec4f_t( +0.5f, +0.5f, 0.0f, 1.0f ) ;
        array[3].pos = motor::math::vec4f_t( +0.5f, -0.5f, 0.0f, 1.0f ) ;

        array[0].col = motor::math::vec4f_t( 1.0f, 1.0f, 0.0f, 1.0f ) ;
        array[1].col = motor::math::vec4f_t( 1.0f, 0.0f, 0.0f, 1.0f ) ;
        array[2].col = motor::math::vec4f_t( 1.0f, 0.0f, 0.0f, 1.0f ) ;
        array[3].col = motor::math::vec4f_t( 1.0f, 0.0f, 0.0f, 1.0f ) ;
    } ) ;
```

The matching stages, placed inside a `config`, are:

```glsl
vertex_shader
{
    in vec4_t pos : position ;
    in vec4_t col : color0 ;

    out vec4_t pos : position ;
    out vec4_t col : color0 ;

    mat4_t u_proj : projection ;
    mat4_t u_view : view ;
    mat4_t u_world : world ;
    float_t y_offset( 5.0 ) ;

    void main()
    {
        out.col = in.col ;
        vec4_t pos = vec4_t( in.pos.xyz + vec3_t( 0.0, y_offset, 0.0 ), 1.0 ) ;
        out.pos = u_proj * u_view * u_world * pos ;
    }
}

pixel_shader
{
    in vec4_t col : color0 ;
    out vec4_t color : color ;

    void main()
    {
        out.color = in.col ;
    }
}
```

Here, `world` identifies the object's world matrix, `view` the rendering camera's
view matrix, and `projection` its projection matrix. The application or scene
layer supplies their values. The default `y_offset` shifts the quad by five
local units; account for that offset when positioning the camera.

### Names versus roles

```glsl
mat4_t view_matrix : view ;
vec3_t sun_direction : light_direction ;
```

`view_matrix` and `sun_direction` are variable names. `view` and
`light_direction` describe their roles. A graphics variable set addresses the
names; binding metadata lets higher layers find those names by role.

Common bindings in `msl/enums.hpp` include:

| Group | Bindings |
| --- | --- |
| Geometry | `position`, `normal`, `tangent`, `texcoord0` through `texcoord7` |
| Color outputs/attributes | `color0` through `color7`; `color` aliases `color0` |
| Transform/camera | `world`, `view`, `projection`, `camera`, `camera_position` |
| Lighting/shadows | `light_direction`, `light_view`, `light_projection`, `light_shadow_map` |
| Other declared roles | `object`, `viewport`, `camera_clip` |
| Stage/system values | `vertex_id`, `primitive_id`, `instance_id`, `depth` |

A binding must make sense for its stage and variable type. Not every role listed
in the enum is automatically populated by every consumer. For example,
`camera_clip` is documented in the enum as `(near, far, 1/near, 1/far)`, but that
does not mean every scene render path supplies it.

In particular, `: world` does not make a standalone graphics object discover a
scene transform. Either the application writes the matrix, or a scene component
and visitor do so. Custom user variable names need no new binding enum; new
semantic roles require corresponding parser/mapping/consumer support.

### Combined view/projection values

The current binding table has separate `view` and `projection` semantics, but no
`view_projection` semantic. An application can still supply an ordinary named
matrix variable:

```glsl
mat4_t u_view_projection ;
// Inside the vertex shader main():
out.pos = u_view_projection * u_world * vec4_t( in.pos, 1.0 ) ;
```

Its value is `camera.get_proj_matrix() * camera.get_view_matrix()`. The name does
not cause automatic population. The RTT and pulling-field tests explicitly write
it from C++; this is an application choice, not a requirement of MSL. Use the
separate bindings when view-space calculations or existing scene consumers need
them. A combined semantic would need explicit binding and consumer support.

## Types and expressions

Common types are `float_t`, `int_t`, `uint_t`, `bool_t`, `vec2_t`, `vec3_t`,
`vec4_t`, `mat2_t`, `mat3_t`, `mat4_t` and `tex2d_t`. The type table also includes
integer vectors, `tex1d_t`, `tex2d_array_t` and `data_buffer_t`; consult the target
generator before relying on less frequently used combinations.

Use explicit construction and matching scalar types:

```glsl
vec3_t white = as_vec3( 1.0 ) ;
vec3_t offset = vec3_t( 0.0, 2.0, 0.0 ) ;
vec4_t point = vec4_t( offset, 1.0 ) ;
float_t facing = dot( normal, direction ) ;
vec3_t tinted = albedo ' light_color ;
```

- `as_vec2/3/4(x)` broadcast one scalar to all components. Prefer these helpers
  over relying on a target compiler's single-argument vector constructor.
- `dot(a,b)` explicitly expresses a dot product.
- The apostrophe operator `'` expresses component-wise multiplication; generators
  map it to the target's component-wise operation.
- Use `*` for matrix/vector transforms and supported scalar arithmetic. Do not
  rely on ambiguous vector/vector `*` when `dot` or `'` expresses the intent.
- C-like functions, conditionals, loops and comments are used in shader bodies.

MSL is not a full GLSL/HLSL type checker. Valid-looking source may fail later in
the target compiler. Explicit types and small helper functions make those failures
easier to isolate.

## Default values

Stage variables can carry defaults:

```glsl
float_t exposure( 1.0 ) ;
vec3_t tint( 1.0, 1.0, 1.0 ) ;
vec4_t base_color( 0.2, 0.6, 0.9, 1.0 ) ;
```

These are defaults for graphics variables, not constants baked into every shader
invocation. The inspected GL4 path builds a default-value set and fills missing
variables when connecting a set. Existing application values are not simply
overwritten on each draw. Do not assume every type accepted by the type table
also has implemented default-value handling.

## Textures and render targets

```glsl
tex2d_t albedo_texture ;
tex2d_t scene_texture ;

// Inside a pixel shader with input uv:
vec4_t material = texture( albedo_texture, in.uv ) ;
vec4_t scene = rt_texture( scene_texture, in.uv ) ;
```

`texture` samples an ordinary texture. `rt_texture` samples a render-target
texture using Motor's coordinate convention. In the inspected HLSL generator,
the latter samples `(uv.x, 1.0 - uv.y)`; GLSL retains the coordinates. Both use
the texture/sampler representation generated for their backend.

`rt_texture_offset` also adapts the offset direction in HLSL. `rt_texcoords`
provides coordinate conversion separately. Do not apply that conversion and
then call `rt_texture` on the already converted coordinates.

These helpers address coordinates, not color space or depth linearization.
They do not automatically perform tone mapping or make arbitrary projection
conventions equivalent. Depth helpers such as `linear_depth` must be used with
the assumptions and arguments implemented by the generator.

Passing a texture through an arbitrary helper-function parameter needs care:
HLSL generation uses a companion sampler named from the texture. A texture
argument alone is not a general texture-plus-sampler forwarding mechanism.
Keep sampling at a supported scope or inspect the generated code when adapting
external shader code.

## Multiple render targets

Pixel outputs select color attachments through bindings:

```glsl
out vec4_t scene_color : color0 ;
out vec4_t bright_color : color1 ;

// Inside main():
out.scene_color = hdr_color ;
out.bright_color = bright_value ;
```

The application creates and binds a framebuffer with matching attachments and
formats. Declaring two outputs does not create that framebuffer, configure
blending or schedule a bloom pass. A pixel `depth` output likewise does not
define the projection/depth convention on its own.

## Vertex pulling

`vertex_id`, `data_buffer_t` and `fetch_data` allow a vertex shader to obtain
vertex data from a configured array object instead of ordinary vertex attributes.
For records containing one position vec4 followed by one color vec4:

```glsl
vertex_shader
{
    uint_t vid : vertex_id ;
    data_buffer_t u_vertices ;
    out vec4_t pos : position ;
    out vec4_t color : color0 ;

    void main()
    {
        out.pos = fetch_data( u_vertices, vid * 2 ) ;
        out.color = fetch_data( u_vertices, vid * 2 + 1 ) ;
    }
}
```

The matching pixel stage consumes `color0`. On the application side, create an
`array_object` with a data buffer containing those two vec4 fields per record,
configure it before the MSL object, and set:

```cpp
variables->array_variable( "u_vertices" )->set( "pulled_vertices" ) ;
```

`fetch_data` indexes vec4 elements for this layout, not C++ records or bytes. The
stride and index arithmetic are the shader's responsibility. Indexed draws must
be tested with non-sequential indices, not just a monotonically increasing list.

`06_vertex_pulling.cpp` compares this path with a conventional vertex-buffer quad.
`07_vertex_pulling_field.cpp` uses two arrays: shared cube data and per-object
position/scale/color. Its shader derives the cube and corner from `vertex_id`.
This is NOT hardware instancing: its index buffer and dummy vertex buffer grow
with cube count, even though mesh attributes are shared through the array.

The current samples still provide geometry/index data and an unused vertex
buffer for the existing draw path. Do not infer a general vertex-buffer-free API,
base-vertex coverage, or all data-buffer layouts from these examples.

## Libraries

Libraries provide reusable functions and values:

```glsl
library demo_math
{
    vec3_t shift( vec3_t p )
    {
        return p + vec3_t( 0.0, 1.0, 0.0 ) ;
    }
}
```

A shader can call `msl.demo_math.shift( in.pos )`. Libraries may be nested;
their names form a qualified symbol path. Local shader functions can also be
used without a library when reuse across configs is unnecessary.

Library source must reach the relevant backend's MSL database before dependent
shader generation. A qualified symbol is not a filesystem import. Existing
samples load source through `io::database`, add it to an MSL object and configure
the library before the dependent shader. The dependency resolver collects
referenced functions/values and reports missing symbols.

Built-ins include ordinary math operations and generated helper functions such
as `noise_1d`, `snoise_2d`, `snoise_3d`, `iqnoise` and `fbm_1d`. Names alone are
not an overload reference: supported argument counts/types are defined by the
generator replacements and helper fragments.

### Noise built-ins

The original noise notes remain useful for procedural shading. The implementation
credits [this collection of GLSL noise functions](https://gist.github.com/patriciogonzalezvivo/670c22f3966e662d2f83)
as the source for many of the noise helpers.

| Family | MSL entry points |
| --- | --- |
| Random values | `rand_1d`, `rand_4d` |
| Scalar noise | `noise_1d` |
| Perlin noise | `perlin_1d`, `perlin_2d`, `perlin_3d` |
| Simplex noise | `snoise_2d`, `snoise_3d` |
| IQ noise | `iqnoise` |
| Fractal Brownian motion | `fbm_1d` |

Typical expressions inside a shader function, with `x` already defined:

```glsl
float_t n_fbm = fbm_1d( vec3_t( x * 15.8, 2.93, 0.0 ) ) ;
float_t n_iq = iqnoise( vec2_t( x * 15.3, 0.0 ), 0.5, 0.5 ) ;
float_t n_simplex = snoise_3d( vec3_t( x * 15.8, 2.93, 0.0 ) ) * 0.5 + 0.5 ;
```

`iqnoise` takes a 2D coordinate and two control values; the original example uses
values in `[0,1]`. The GLSL4 `fbm_1d` replacement accepts an optional second
argument for the octave count and supplies `5` when omitted. These are examples,
not a promise that every scalar/vector overload exists on every generator.
Use the helper signatures in the selected generator as the precise reference.

More examples are available in the [Motor sample repository](https://github.com/aconstlink/motor_suites).

## Using an MSL object

This construction fragment assumes `source` contains the small shader above
and geometry named `mesh_geometry` will be configured before use:

```cpp
motor::graphics::msl_object_t shader( "mesh_shader" ) ;
shader.add( motor::graphics::msl_api_type::msl_4_0, source ) ;
size_t const geometry_id = shader.link_geometry( "mesh_geometry" ) ;

auto variables = motor::shared( motor::graphics::variable_set_t() ) ;
variables->data_variable<motor::math::vec4f_t>( "base_color" )->set(
    motor::math::vec4f_t( 0.8f, 0.3f, 0.2f, 1.0f ) ) ;
size_t const variable_set_id = shader.add_variable_set( motor::move( variables ) ) ;
```

Before drawing, also supply `u_world`, `u_view` and `u_proj`, either directly or
through the scene layer. After backend configuration and successful readiness,
a draw selects a geometry link and variable set:

```cpp
motor::graphics::gen4::backend_t::render_detail_t detail ;
detail.geo = geometry_id ;
detail.varset = variable_set_id ;
fe->render( &shader, detail ) ;
```

The construction and draw snippets are not an ownership/lifecycle wrapper.
Keep `shader`, its variables and linked resources alive through asynchronous
use, configure for each backend used, and release backend resources before
destroying their owners. Do not treat returning from `fe->render` as completion
or overwrite one set repeatedly to represent several outstanding draws.

One MSL object can hold multiple geometry links and variable sets. Selecting
`detail.varset` selects data, not a different shader config. See
[Graphics System](Graphics-System) for lifecycle and [Variable Bridges](Variable-Bridges)
for connecting typed Wire slots to these variables.

## Compilation, bindings and live changes

`msl_object` exposes a default compilation listener and allows additional
listeners. Successful compilation supplies `shader_bindings_t`: vertex input,
vertex output and semantic variable-binding metadata. This is useful for
finding a variable by role; it is not a complete portable GPU buffer-layout API.

For example, after obtaining successful bindings:

```cpp
motor::graphics::shader_bindings_t bindings ;
if( shader.get_if_successful( bindings ) )
{
    motor::string_t name ;
    if( bindings.has_variable_binding(
        motor::graphics::binding_point::world_matrix, name ) )
    {
        // Find the matrix variable named by 'name' in the chosen variable set.
    }
}
```

`reset_and_successful` consumes the listener's change state, unlike the query
above. Coordinate consumers instead of having unrelated systems reset the same
notification. Per-backend readiness still matters in multi-window applications.

For source replacement, `clear_shaders().add(...)` changes the object's source
and configuration is requested again. File monitoring/reloading is surrounding
application or manager logic, not an effect of writing a `config` declaration.
Scene MSL components use compilation notifications to rebuild variable bindings
and bridges. Cached pointers or slot connections must respect that rebuild;
new shader declarations must not leave old assumptions in application code.

## Configs and current boundaries

The parser accepts multiple configs and records a `use config` selection.
However, the inspected database/backend path does not consume `doc.use_config`
as a config selector, and `msl_object` exposes no explicit config-selection
argument. Do not rely on those declarations as a completed runtime pass switch.
Use a clearly defined shader config per renderable MSL object for the basic path.

Technique/phase/quality selection, shader-defined render states and material
composition are not documented here as implemented MSL features. Keep pass
selection and render-state setup in the existing application/scene mechanisms.
Likewise, do not assume a general `#define` variant system or arbitrary GLSL/HLSL
source compatibility.

## Debugging and source map

When a shader fails, check missing library symbols, target compiler diagnostics,
vertex attribute compatibility, variable names/types and resource configuration.
For backend differences, inspect generated expressions, texture coordinates and
matrix/depth assumptions before changing the scene's transforms.

Useful locations in the Motor repository:

| Source | Responsibility |
| --- | --- |
| `msl/parser.cpp`, `msl/parser_structs.hpp` | Parsing and intermediate descriptions |
| `msl/enums.hpp` | Types, semantic bindings and built-in names |
| `msl/database.hpp`, `msl/dependency_resolver.hpp` | Symbols and dependency resolution |
| `msl/generators/*_generator.cpp` | Target replacements and generated helpers |
| `graphics/object/msl_object.h` | Graphics-facing source/resource interface |
| `graphics/shader/compilation_listener.h`, `shader_bindings.hpp` | Notifications and binding metadata |
| `scene/component/graphics/msl_component.cpp`, `render_data_set.hpp` | Scene integration and variable consumers |

Examples in `motor_suites`: `suite_graphics/11_0_msl_auto.cpp`,
`11_1_msl_libraries.cpp`, `11_2_msl_buildins_1.cpp`, `11_3_msl_buildins_2.cpp`,
their `working/shaders` files, and the parser/generator examples under `suite_msl`.
The older `msl/README.md` still contains NSL/Natus-era notes; do not use its old
camera convention or incomplete feature descriptions as the current contract.
