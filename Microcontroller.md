# Microcontroller
This chapter has a documentation for the stm32 program written in HAL library and logic description for the **spectral clock** project. The idea for the application working is to checking in the main loop the states which are set in callbacks functions. This provides that processor time is more or less exactly the same in every interruption. There are 3 main states. First of all state for zero crossing detection. Phototransistor is a benchmark and when he notify an interruption the timer start counting till second interruption occur. This time is the time of one ratio. Then that time is divided by 360 degrees and in each degree in two dimentional array is defined order of switching on or off leds. For every degree in addition the interrupt is reported and the function for setting leds is called. Finally the event for picture change notified by uart (user action).

## 2 Microcontroller documentation
  - 2.1 [service.h](#service)
    - 2.1.1 [structures](#service_structures)
    - 2.1.2 [enumerations](#service_enums)
    - 2.1.3 [functions](#service_functions)
  - 2.2 [main.h](#main)
    - 2.2.1 [functions](#main_functions)
  - 2.2 [test.h](#test)
    - 2.2.1 [functions](#test_functions)
  - 2.2 [callbacks.h](#callback)
    - 2.2.1 [functions](#callback_functions)

<a name="service" />

## service.h

<a name="service_structures" />

### Structures

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`ENGINE_TIM`](#struct_e_n_g_i_n_e___t_i_m) | struct represanting timer for counting the time of whole ratio
`struct `[`EVENTS`](#struct_e_v_e_n_t_s) | events updated by particular callbacks. Directs the program execution.
`struct `[`LED`](#struct_l_e_d) | struct represanting particular LED instance with port and pin
`struct `[`LED_LATCH`](#struct_l_e_d___l_a_t_c_h) | struct represanting one of latches with port and pin also the array with leds instances
`struct `[`PICTURE`](#struct_p_i_c_t_u_r_e) | the picture displayed by leds
`struct `[`PICTURE_TIM`](#struct_p_i_c_t_u_r_e___t_i_m) | struct represanting timer for counting the time of leds switching on in smallest angle

<a name="struct_e_n_g_i_n_e___t_i_m" />

### struct `ENGINE_TIM` 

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

### struct `EVENTS` 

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

### struct `LED`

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

### struct `LED_LATCH`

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

### struct `PICTURE`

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

### struct `PICTURE_TIM`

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

<a name="service_enums" />

## Enumerations

#### `enum  	UPPER_LEDS` { 
  U9, U8, U7, U6, 
  U5, U4, U3, U1 
}
leds for upper latch from up to down on schema 
 
#### `enum  	LOWER_LEDS` { 
  U32, U30, U28, U25, 
  U24, U22, U20, U17 
}
leds for lower latch from up to down on schema 

<a name="service_functions" />

## Functions

#### `void 	latch_data (led_latch_t a_latch)`
latches states which are in leds array in led_latch_t instance
 
#### `void 	update_leds (picture_t a_picture)`
sets information from the picture data into leds in particular latches.
 
#### `void 	update_resolution_time (engine_tim_t *a_engine, picture_tim_t *a_picture_tim)`
updates resolution time
 
#### `void 	change_picture (uint8_t a_picture_idx, picture_t *a_picture)`
change picture 'A' -> HALF_WHEEL 'B' -> CLOCK 'C' -> ONYKS

<a name="main" />

## main.h

<a name="main_functions" />

### Functions

#### `void init_leds (void)`

init leds instances 

#### `void init_upper_leds (void)`

init leds instances in upper latch 

#### `void init_lower_leds (void)`

init leds instances in lower latch 

<a name="test" />

## test.h

<a name="test_functions" />

### Functions

#### `void test_power_suply (void)`
enable to switch on 3 leds after switching on power supply 
 
#### `void test_leds_and_latch (void)`
test view leds 

<a name="callback" />

## callback.h
Implementation of the collbacks

<a name="callback_functions" />

### Functions

#### `void 	HAL_TIM_PeriodElapsedCallback (TIM_HandleTypeDef *htim)`
 
#### `void 	HAL_GPIO_EXTI_Callback (uint16_t GPIO_Pin)`
 
#### `void 	HAL_UART_RxCpltCallback (UART_HandleTypeDef *huart)`