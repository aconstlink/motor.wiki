## configs

## shaders

### vertex shader
 The vertex shader takes the input attributes of a vertex buffer and make them available in the this shader. The bindings are tight to the buffer layout which is defined in the code like this:

``` c++
auto vb = motor::graphics::vertex_buffer_t()
              .add_layout_element( motor::graphics::vertex_attribute::position,
                  motor::graphics::type::tfloat, motor::graphics::type_struct::vec4 )
              .add_layout_element( motor::graphics::vertex_attribute::color0,
                  motor::graphics::type::tfloat, motor::graphics::type_struct::vec4 )
              .resize( 4 )
              .update< vertex >( [ = ]( vertex * array, size_t const ne )
{
    array[ 0 ].pos = motor::math::vec4f_t( -0.5f, -0.5f, 0.0f, 1.0f );
    array[ 1 ].pos = motor::math::vec4f_t( -0.5f, +0.5f, 0.0f, 1.0f );
    array[ 2 ].pos = motor::math::vec4f_t( +0.5f, +0.5f, 0.0f, 1.0f );
    array[ 3 ].pos = motor::math::vec4f_t( +0.5f, -0.5f, 0.0f, 1.0f );

    array[ 0 ].col = motor::math::vec4f_t( 1.0f, 1.0f, 0.0f, 1.0f );
    array[ 1 ].col = motor::math::vec4f_t( 1.0f, 0.0f, 0.0f, 1.0f );
    array[ 2 ].col = motor::math::vec4f_t( 1.0f, 0.0f, 0.0f, 1.0f );
    array[ 3 ].col = motor::math::vec4f_t( 1.0f, 0.0f, 0.0f, 1.0f );
} );

```
This code snippet defines a quad in vertex buffer with the attributes position and color. More attribute bindings can be found in `motor::graphics::vertex_attribute`

So the vertex shader looks like this for example:

``` glsl
vertex_shader
{
    in vec4_t pos : position ;
    in vec4_t col : color0 ;                           

    out vec4_t pos : position ;
    out vec4_t col ;

    mat4_t u_proj : projection ;
    mat4_t u_view : view ;
    mat4_t u_world : world ;

    float_t y_offset(5.0) ;

    void main()
    {
        out.col = in.col ;
        vec4_t pos = vec4_t( in.pos.xyz + vec3_t(0.0, y_offset, 0.0), 1.0 ) ;
        out.pos = u_proj * u_view * u_world * pos ;
    }
}
```
In msl you specify an input binding, or a binding in general with a `:` after a input variable name like this:
``` glsl 
in vec4_t pos : position ;
```

So the input variable pos will receive the positions from the vertex buffer.

The shader contains even more variable bindings. In the example, `projection`, `view`, and `world` are bindings which will receive the current values set by the application. 

- `world` : The objects world matrix
- `view` : The current view matrix used from the rendering camera
- `projection` : The current projection matrix used from the rendering camera

There are more binding points specified in `motor::msl::binding` which are all allowed binding points which are very contex specific. Vertex shader binding points can be found in `motor::graphics::binding_point`.

### geometry shader

### pixel shader




# Special Buildins:

### Noise
Mostly taken from [here](https://gist.github.com/patriciogonzalezvivo/670c22f3966e662d2f83)

```c++
float rand_1d( float | vec2 | vec3 | vec4 )
vec4 rand_4d( vec4 )
float noise_1d( float | vec2 | vec3 )
float perlin_1d( vec2, int iter )  
float perlin_2d( vec2 )  
flaot perlin_3d( vec3 )  
float snoise_2d( vec2 )  
float snoise_3d( vec3 )  
float iqnoise( vec2, float u E [0,1], float v E [0,1] )  
float fbm_1d( float | vec2 | vec3 , opt int oct ) 
```

Those build-ins can be freely used like so:
```
float_t n = fbm_1d( vec3_t( x * 15.8, 2.93  ) ) ;
float_t n = iqnoise( vec2_t( x * 15.3  ), 0.5, 0.5 );
float_t n = snoise_3d( vec3_t( x * 15.8, 2.93  ) ) * 0.5 + 0.5 ;
```
Please also check out the [motor sample repo](https://github.com/aconstlink/motor_suites).