# Microcontroller
This chapter has a logic description for the **spectral clock** project. 



## Structures

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`ENGINE_TIM`](#struct_e_n_g_i_n_e___t_i_m) | struct represanting timer for counting the time of whole ratio
`struct `[`EVENTS`](#struct_e_v_e_n_t_s) | events updated by particular callbacks. Directs the program execution.
`struct `[`LED`](#struct_l_e_d) | struct represanting particular LED instance with port and pin
`struct `[`LED_LATCH`](#struct_l_e_d___l_a_t_c_h) | struct represanting one of latches with port and pin also the array with leds instances
`struct `[`PICTURE`](#struct_p_i_c_t_u_r_e) | the picture displayed by leds
`struct `[`PICTURE_TIM`](#struct_p_i_c_t_u_r_e___t_i_m) | struct represanting timer for counting the time of leds switching on in smallest angle

<a name="struct_e_n_g_i_n_e___t_i_m" />

## struct `ENGINE_TIM` 

struct represanting timer for counting the time of whole ratio

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint32_t `[`ratio_time`](#struct_e_n_g_i_n_e___t_i_m_1a95cf5aa7e6af5d643323cce7724a29f4) | The time of whole ratio
`public TIM_HandleTypeDef * `[`htim`](#struct_e_n_g_i_n_e___t_i_m_1aa5e929fb69a4cfa4496706bf4bd02669) | The timer instance for example *htim4

<a name="struct_e_n_g_i_n_e___t_i_m_1a95cf5aa7e6af5d643323cce7724a29f4" />

#### `public uint32_t `[`ratio_time`](#struct_e_n_g_i_n_e___t_i_m_1a95cf5aa7e6af5d643323cce7724a29f4)

The time of whole ratio

<a name="struct_e_n_g_i_n_e___t_i_m_1aa5e929fb69a4cfa4496706bf4bd02669" />

#### `public TIM_HandleTypeDef * `[`htim`](#struct_e_n_g_i_n_e___t_i_m_1aa5e929fb69a4cfa4496706bf4bd02669) 

The timer instance for example *htim4

<a name="struct_e_v_e_n_t_s" />

## struct `EVENTS` 

events updated by particular callbacks. Directs the program execution.

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`was_leds_event`](#struct_e_v_e_n_t_s_1a7cbf97b5ba85d6edc3cac909ef10e55c) | event occured from picture timer. Update led information by the data from image
`public bool `[`was_engine_event`](#struct_e_v_e_n_t_s_1a371d5734376c3dc2b5fb41e8f5cfeb3c) | event occured from engine timer - update resolution time when response from sensor
`public bool `[`was_bluetooth_event`](#struct_e_v_e_n_t_s_1a3e62c4f9d468fb6a8df38073dff0a253) | event occured from uart so change picture depending on user command by bluetooth

<a name="struct_e_v_e_n_t_s_1a7cbf97b5ba85d6edc3cac909ef10e55c" />

#### `public bool `[`was_leds_event`](#struct_e_v_e_n_t_s_1a7cbf97b5ba85d6edc3cac909ef10e55c)

event occured from picture timer. Update led information by the data from image

<a name="struct_e_v_e_n_t_s_1a371d5734376c3dc2b5fb41e8f5cfeb3c" />

#### `public bool `[`was_engine_event`](#struct_e_v_e_n_t_s_1a371d5734376c3dc2b5fb41e8f5cfeb3c)

event occured from engine timer - update resolution time when response from sensor

<a name="struct_e_v_e_n_t_s_1a3e62c4f9d468fb6a8df38073dff0a253" />

#### `public bool `[`was_bluetooth_event`](#struct_e_v_e_n_t_s_1a3e62c4f9d468fb6a8df38073dff0a253)

event occured from uart so change picture depending on user command by bluetooth

<a name="struct_l_e_d" />

## struct `LED`

struct represanting particular [LED](#struct_l_e_d) instance with port and pin

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public GPIO_TypeDef * `[`GPIOx`](#struct_l_e_d_1a51708b925722c5a1d7360826fe72a9ab) | For example GPIOA
`public uint16_t `[`pin`](#struct_l_e_d_1aead8c9f9715ef925eafc34151b6fbdfb) | For example GPIO_PIN_10

<a name="struct_l_e_d_1a51708b925722c5a1d7360826fe72a9ab" />

#### `public GPIO_TypeDef * `[`GPIOx`](#struct_l_e_d_1a51708b925722c5a1d7360826fe72a9ab)

For example GPIOA

<a name="struct_l_e_d_1aead8c9f9715ef925eafc34151b6fbdfb" />

#### `public uint16_t `[`pin`](#struct_l_e_d_1aead8c9f9715ef925eafc34151b6fbdfb)

For example GPIO_PIN_10

<a name="struct_l_e_d___l_a_t_c_h" />

## struct `LED_LATCH`

struct represanting one of latches with port and pin also the array with leds instances

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public GPIO_TypeDef * `[`GPIOx`](#struct_l_e_d___l_a_t_c_h_1acfc973696a9b63cbd20f71ceb42ee1df) | For example GPIOA
`public uint16_t `[`pin`](#struct_l_e_d___l_a_t_c_h_1a2697d547dbb223948a1d20456db05bef) | For example GPIO_PIN_10
`public `[`led_t`](#struct_l_e_d)` `[`leds`](#struct_l_e_d___l_a_t_c_h_1a32d9a799b743577923e94ab791373192) | The array of leds instances **See also**: [LED](#struct_l_e_d)

<a name="struct_l_e_d___l_a_t_c_h_1acfc973696a9b63cbd20f71ceb42ee1df" />

#### `public GPIO_TypeDef * `[`GPIOx`](#struct_l_e_d___l_a_t_c_h_1acfc973696a9b63cbd20f71ceb42ee1df) 

For example GPIOA

<a name="struct_l_e_d___l_a_t_c_h_1a2697d547dbb223948a1d20456db05bef" />

#### `public uint16_t `[`pin`](#struct_l_e_d___l_a_t_c_h_1a2697d547dbb223948a1d20456db05bef) 

For example GPIO_PIN_10

<a name="struct_l_e_d___l_a_t_c_h_1a32d9a799b743577923e94ab791373192" />

#### `public `[`led_t`](#struct_l_e_d)` `[`leds`](#struct_l_e_d___l_a_t_c_h_1a32d9a799b743577923e94ab791373192)

The array of leds instances **See also**: [LED](#struct_l_e_d)

<a name="struct_p_i_c_t_u_r_e" />

## struct `PICTURE`

the picture displayed by leds

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint8_t* `[`data`](#struct_p_i_c_t_u_r_e_1ae753754142009261eb9fc42c2d32af72) | The data to display usually in picture.h
`public int `[`step`](#struct_p_i_c_t_u_r_e_1a1073fabddc8e98b0ca92bed4f7242e3f) | the part of resolution for example if resolution 360 then from 0 to 359. It is the part of an image **See also**: picture.h

<a name="struct_p_i_c_t_u_r_e_1ae753754142009261eb9fc42c2d32af72" />

#### `public uint8_t* `[`data`](#struct_p_i_c_t_u_r_e_1ae753754142009261eb9fc42c2d32af72)

The data to display usually in picture.h

<a name="struct_p_i_c_t_u_r_e_1a1073fabddc8e98b0ca92bed4f7242e3f" />

#### `public int `[`step`](#struct_p_i_c_t_u_r_e_1a1073fabddc8e98b0ca92bed4f7242e3f) 

the part of resolution for example if resolution 360 then from 0 to 359. It is the part of an image **See also**: picture.h

<a name="struct_p_i_c_t_u_r_e___t_i_m" />

## struct `PICTURE_TIM`

struct represanting timer for counting the time of leds switching on in smallest angle

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint32_t `[`resolution_time`](#struct_p_i_c_t_u_r_e___t_i_m_1ae44652306b65f37915c24a4c344733b5) | The time of switching or no led in smallest angle described by resolution
`public uint32_t `[`resolution`](#struct_p_i_c_t_u_r_e___t_i_m_1a3d06b455814460a24c468ebcd99d3816) | How much angles will be in whole circle
`public TIM_HandleTypeDef * `[`htim`](#struct_p_i_c_t_u_r_e___t_i_m_1ae83c4bfd7070876e22da472393b7a7a8) | The timer instance for example *htim4

<a name="struct_p_i_c_t_u_r_e___t_i_m_1ae44652306b65f37915c24a4c344733b5" />

#### `public uint32_t `[`resolution_time`](#struct_p_i_c_t_u_r_e___t_i_m_1ae44652306b65f37915c24a4c344733b5)

The time of switching or no led in smallest angle described by resolution

<a name="struct_p_i_c_t_u_r_e___t_i_m_1a3d06b455814460a24c468ebcd99d3816" />

#### `public uint32_t `[`resolution`](#struct_p_i_c_t_u_r_e___t_i_m_1a3d06b455814460a24c468ebcd99d3816)

How much angles will be in whole circle

<a name="struct_p_i_c_t_u_r_e___t_i_m_1ae83c4bfd7070876e22da472393b7a7a8" />

#### `public TIM_HandleTypeDef * `[`htim`](#struct_p_i_c_t_u_r_e___t_i_m_1ae83c4bfd7070876e22da472393b7a7a8)

<a name="struct_e_n_g_i_n_e___t_i_m_1a95cf5aa7e6af5d643323cce7724a29f4" />

The timer instance for example *htim4

