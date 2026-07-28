## configs

### use statement
Currently not available.

```
config name
{}

use config name 
{}

use config name ;
```

Special Buildins:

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