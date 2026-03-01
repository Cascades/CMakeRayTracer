# CMakeList.txt : Top-level CMake project file, do global configuration
# and include sub-projects here.
#
cmake_minimum_required (VERSION 3.8)

project ("CMakeRayTracer")

if(NOT DEFINED resWidth)
  message(FATAL_ERROR "A resWidth must be defined. Use -DresWidth.")
endif()

if(NOT DEFINED resHeight)
  message(FATAL_ERROR "A resHeight must be defined. Use -DresHeight.")
endif()

if(NOT DEFINED sensorWidth)
  message(FATAL_ERROR "A sensorWidth must be defined. Use -DsensorWidth.")
endif()

if(NOT DEFINED sensorHeight)
  message(FATAL_ERROR "A sensorHeight must be defined. Use -DsensorHeight.")
endif()

if(NOT DEFINED precision)
  message(FATAL_ERROR "A precision must be defined. Use -Dprecision.")
endif()


macro(PrintAsFloat v)
    set(PrintAsFloat_precision_str "${precision}")
    string(LENGTH ${PrintAsFloat_precision_str} PrintAsFloat_precision_str_len)

    set(PrintAsFloat_v_str "${${v}}")
    string(LENGTH ${PrintAsFloat_v_str} PrintAsFloat_v_str_len)

    set(PrintAsFloat_final_str "")

    if(${PrintAsFloat_v_str_len} LESS ${PrintAsFloat_precision_str_len})
      string(APPEND PrintAsFloat_final_str "0.")

      math(EXPR PrintAsFloat_len_diff "${PrintAsFloat_precision_str_len} - ${PrintAsFloat_v_str_len} - 1" OUTPUT_FORMAT DECIMAL)

      if (${PrintAsFloat_len_diff} GREATER 0)
        foreach(PrintAsFloat_paddingZero PrintAsFloat_len_diff)
          string(APPEND PrintAsFloat_final_str "0")
        endforeach()
      endif()

      string(APPEND PrintAsFloat_final_str ${PrintAsFloat_v_str})
    else()
      math(EXPR PrintAsFloat_len_diff "${PrintAsFloat_v_str_len} - ${PrintAsFloat_precision_str_len} + 1" OUTPUT_FORMAT DECIMAL)

      string(SUBSTRING ${PrintAsFloat_v_str} 0 ${PrintAsFloat_len_diff} PrintAsFloat_first)
      string(SUBSTRING ${PrintAsFloat_v_str} ${PrintAsFloat_len_diff} ${PrintAsFloat_v_str_len} PrintAsFloat_second)

      string(APPEND PrintAsFloat_final_str ${PrintAsFloat_first})
      string(APPEND PrintAsFloat_final_str ".")
      string(APPEND PrintAsFloat_final_str ${PrintAsFloat_second})
    endif()

    message(${PrintAsFloat_final_str})
endmacro()

macro(PrintVec vec)
  list(GET ${vec} 0 PrintVec_temp_x)
  list(GET ${vec} 1 PrintVec_temp_y)
  list(GET ${vec} 2 PrintVec_temp_z)

  PrintAsFloat(PrintVec_temp_x)
  PrintAsFloat(PrintVec_temp_y)
  PrintAsFloat(PrintVec_temp_z) 
endmacro()

macro(Float ret v)
  math(EXPR Float_res "${v} * ${precision}" OUTPUT_FORMAT DECIMAL)
  set(${ret} ${Float_res})
endmacro()

macro(Vec3 ret x y z)
  math(EXPR Vec3_resX "${x} * ${precision}" OUTPUT_FORMAT DECIMAL)
  math(EXPR Vec3_resY "${y} * ${precision}" OUTPUT_FORMAT DECIMAL)
  math(EXPR Vec3_resZ "${z} * ${precision}" OUTPUT_FORMAT DECIMAL)
  set(${ret} ${Vec3_resX} ${Vec3_resY} ${Vec3_resZ})
endmacro()

macro(FloatMath ret float0 op float1)
  set(FloatMath_float0 ${${float0}})
  if(${op} STREQUAL "/")
    math(EXPR FloatMath_float0 "${${float0}} * ${precision}" OUTPUT_FORMAT DECIMAL)
  endif()

  math(EXPR res "${FloatMath_float0} ${op} ${${float1}}" OUTPUT_FORMAT DECIMAL)

  if(${op} STREQUAL "*")
    math(EXPR res "${res} / ${precision}" OUTPUT_FORMAT DECIMAL)
  endif()

  set(${ret} ${res})
endmacro()

macro(VecMath ret vec0 op vec1)
  list(LENGTH ${vec0} VecMath_vec0_len)
  list(LENGTH ${vec1} VecMath_vec1_len)

  if (${VecMath_vec0_len} GREATER 1)
    list(GET ${vec0} 0 VecMath_vec0_x)
    list(GET ${vec0} 1 VecMath_vec0_y)
    list(GET ${vec0} 2 VecMath_vec0_z)
  else()
    set(VecMath_vec0_x ${${vec0}})
    set(VecMath_vec0_y ${${vec0}})
    set(VecMath_vec0_z ${${vec0}})
  endif()

  if (${VecMath_vec1_len} GREATER 1)
    list(GET ${vec1} 0 VecMath_vec1_x)
    list(GET ${vec1} 1 VecMath_vec1_y)
    list(GET ${vec1} 2 VecMath_vec1_z)
  else()
    set(VecMath_vec1_x ${${vec1}})
    set(VecMath_vec1_y ${${vec1}})
    set(VecMath_vec1_z ${${vec1}})
  endif()

  FloatMath(VecMath_res_x VecMath_vec0_x ${op} VecMath_vec1_x)
  FloatMath(VecMath_res_y VecMath_vec0_y ${op} VecMath_vec1_y)
  FloatMath(VecMath_res_z VecMath_vec0_z ${op} VecMath_vec1_z)

  set(${ret} ${VecMath_res_x} ${VecMath_res_y} ${VecMath_res_z})
endmacro()

macro(VecCross ret vec0 vec1)
  list(GET ${vec0} 0 VecCross_vec0_x)
  list(GET ${vec0} 1 VecCross_vec0_y)
  list(GET ${vec0} 2 VecCross_vec0_z)

  list(GET ${vec1} 0 VecCross_vec1_x)
  list(GET ${vec1} 1 VecCross_vec1_y)
  list(GET ${vec1} 2 VecCross_vec1_z)

  FloatMath(VecCross_res_x_0 VecCross_vec0_y "*" VecCross_vec1_z)
  FloatMath(VecCross_res_x_1 VecCross_vec0_z "*" VecCross_vec1_y)
  FloatMath(VecCross_res_x VecCross_res_x_0 "-" VecCross_res_x_1)

  FloatMath(VecCross_res_y_0 VecCross_vec0_z "*" VecCross_vec1_x)
  FloatMath(VecCross_res_y_1 VecCross_vec0_x "*" VecCross_vec1_z)
  FloatMath(VecCross_res_y VecCross_res_y_0 "-" VecCross_res_y_1)

  FloatMath(VecCross_res_z_0 VecCross_vec0_x "*" VecCross_vec1_y)
  FloatMath(VecCross_res_z_1 VecCross_vec0_y "*" VecCross_vec1_x)
  FloatMath(VecCross_res_z VecCross_res_z_0 "-" VecCross_res_z_1)

  set(${ret} ${VecCross_res_x} ${VecCross_res_y} ${VecCross_res_z})
endmacro()

macro(VecDot ret vec0 vec1)
  list(GET ${vec0} 0 VecDot_vec0_x)
  list(GET ${vec0} 1 VecDot_vec0_y)
  list(GET ${vec0} 2 VecDot_vec0_z)

  list(GET ${vec1} 0 VecDot_vec1_x)
  list(GET ${vec1} 1 VecDot_vec1_y)
  list(GET ${vec1} 2 VecDot_vec1_z)

  FloatMath(VecDot_res_x VecDot_vec0_x "*" VecDot_vec1_x)

  FloatMath(VecDot_res_y VecDot_vec0_y "*" VecDot_vec1_y)

  FloatMath(VecDot_res_z VecDot_vec0_z "*" VecDot_vec1_z)

  FloatMath(VecDot_res_0 VecDot_res_x "+" VecDot_res_y)
  FloatMath(VecDot_res VecDot_res_0 "+" VecDot_res_z)

  set(${ret} ${VecDot_res})
endmacro()

macro(VecNorm ret vec)
  list(GET ${vec} 0 VecNorm_vec_x)
  list(GET ${vec} 1 VecNorm_vec_y)
  list(GET ${vec} 2 VecNorm_vec_z)

  FloatMath(VecNorm_len_0 VecNorm_vec_x "*" VecNorm_vec_x)
  FloatMath(VecNorm_len_1 VecNorm_vec_y "*" VecNorm_vec_y)
  FloatMath(VecNorm_len_2 VecNorm_vec_z "*" VecNorm_vec_z)
  FloatMath(VecNorm_len_3 VecNorm_len_0 "+" VecNorm_len_1)
  FloatMath(VecNorm_len_4 VecNorm_len_3 "+" VecNorm_len_2)

  FloatSqrt(VecNorm_len ${VecNorm_len_4})

  FloatMath(VecNorm_normed_x VecNorm_vec_x "/" VecNorm_len)
  FloatMath(VecNorm_normed_y VecNorm_vec_y "/" VecNorm_len)
  FloatMath(VecNorm_normed_z VecNorm_vec_z "/" VecNorm_len)

  set(${ret} ${VecNorm_normed_x} ${VecNorm_normed_y} ${VecNorm_normed_z})
endmacro()

macro(FloatSqrt ret val)
  # Validate input
  if(${val} LESS 0)
    message(FATAL_ERROR "FloatSqrt: Cannot compute square root of negative number: ${val}")
  endif()

  # Handle special cases
  if(${val} EQUAL 0)
    set(${ret} 0)
  else()
    # Initial guess: use input/2 as starting point
    math(EXPR guess "${val} / 2")

    # If input is very small, start with a better guess
    if(${guess} EQUAL 0)
      set(guess 1)
    endif()

    # Babylonian method iterations
    # For fixed-point: new_guess = (guess + input * 1000 / guess) / 2
    # We iterate a fixed number of times for convergence
        
    set(iteration 0)
    set(max_iterations 20)
    set(prev_guess 0)

    while(${iteration} LESS ${max_iterations})
      # Store previous guess to check convergence
      set(prev_guess ${guess})
            
      # Calculate: (guess + input * 1000 / guess) / 2
      # input * 1000 / guess gives us the fixed-point division
      math(EXPR numerator "${val} * ${precision}")
      math(EXPR quotient "${numerator} / ${guess}")
      math(EXPR sum "${guess} + ${quotient}")
      math(EXPR guess "${sum} / 2")

      # Check for convergence (if guess hasn't changed significantly)
      math(EXPR diff "${guess} - ${prev_guess}")
      if(${diff} LESS 0)
        math(EXPR diff "0 - ${diff}")
      endif()
            
      # If change is less than 1 (in fixed-point space), we've converged
      if(${diff} LESS_EQUAL 1)
        break()
      endif()

      math(EXPR iteration "${iteration} + 1")
    endwhile()
        
    set(${ret} ${guess})
  endif()
endmacro()

macro(SolveQuad retValid ret0 ret1 val0 val1 val2)
  FloatMath(SolveQuad_discr_0 ${val1} "*" ${val1})
  FloatMath(SolveQuad_discr_1 ${val0} "*" ${val2})
  Float(SolveQuad_const_4 4)
  FloatMath(SolveQuad_discr_2 SolveQuad_discr_1 "*" SolveQuad_const_4)
  FloatMath(SolveQuad_discr SolveQuad_discr_0 "-" SolveQuad_discr_2)

  Float(SolveQuad_const_neg_5_0 -5)
  Float(SolveQuad_const_neg_5_1 10)
  FloatMath(SolveQuad_neg_5 SolveQuad_const_neg_5_0 / SolveQuad_const_neg_5_1)

  if(${SolveQuad_discr} LESS 0)
    set(${retValid} 0)
  elseif(discr EQUAL 0)
    FloatMath(SolveQuad_ret0_0 SolveQuad_neg_5 * ${val1})
    FloatMath(SolveQuad_ret0 SolveQuad_ret0_0 * ${val0})
    set(${ret0} ${SolveQuad_ret0})
    set(${ret1} ${SolveQuad_ret0})
  else()
    FloatSqrt(SolveQuad_q_0 ${SolveQuad_discr})
    if (${val1} GREATER 0)
      FloatMath(SolveQuad_q_1 ${val1} + SolveQuad_q_0)
    else()
      FloatMath(SolveQuad_q_1 ${val1} - SolveQuad_q_0)
    endif()
    FloatMath(SolveQuad_q SolveQuad_neg_5 * SolveQuad_q_1)

    FloatMath(SolveQuad_ret0_0 SolveQuad_q / ${val0})
    set(${ret0} ${SolveQuad_ret0_0})
    FloatMath(SolveQuad_ret0_1 ${val2} / SolveQuad_q)
    set(${ret1} ${SolveQuad_ret0_1})
  endif()

  if(${SolveQuad_discr} GREATER_EQUAL 0)
    if(${${ret0}} GREATER ${${ret1}})
      set(SolveQuad_swap_temp ${${ret0}})
      set(${ret0} ${${ret1}})
      set(${ret1} ${SolveQuad_swap_temp})
    endif()

    set(${retValid} 1)
  endif()
endmacro()

macro(HitTest hits dist rayOrigin rayDir sphereCenter sphereRadius)
  VecMath(HitTest_l ${rayOrigin} - ${sphereCenter})

  VecDot(HitTest_a ${rayDir} ${rayDir})

  VecDot(HitTest_b_0 rayDir HitTest_l)
  Float(HitTest_const_2 2)
  FloatMath(HitTest_b HitTest_const_2 * HitTest_b_0)

  VecDot(HitTest_c_0 HitTest_l HitTest_l)
  FloatMath(HitTest_c_1 sphereRadius * sphereRadius)
  FloatMath(HitTest_c HitTest_c_0 - HitTest_c_1)

  SolveQuad(HitTest_solved HitTest_sol0 HitTest_sol1 HitTest_a HitTest_b HitTest_c)

  if(NOT ${HitTest_solved})
    set(${hits} 0)
  else()
    if(${HitTest_sol0} GREATER ${HitTest_sol1})
      set(SolveQuad_swap_temp ${HitTest_sol0})
      set(HitTest_sol0 ${HitTest_sol1})
      set(HitTest_sol1 ${SolveQuad_swap_temp})
    endif()

    if (${HitTest_sol0} LESS 0)
      set(HitTest_sol0 ${HitTest_sol1})
      if (${HitTest_sol0} LESS 0)
        set(${hits} 0)
      endif()
    endif()

    set(${dist} ${HitTest_sol0})

    set(${hits} 1)
  endif()
endmacro()

macro(GetRay ret origin up forward focalLength x y)
  VecMath(GetRay_forward ${forward} "*" ${focalLength})
  VecCross(GetRay_rightUnit ${up} ${forward})
  Float(GetRay_const_neg_1 -1)
  VecMath(GetRay_leftUnit GetRay_rightUnit * GetRay_const_neg_1)
  VecMath(GetRay_downUnit ${up} * GetRay_const_neg_1)

  Float(GetRay_const_2 2)
  
  Float(GetRay_x_f ${x})
  Float(GetRay_rw_f ${resWidth})
  Float(GetRay_sw_f ${sensorWidth})

  # (x - (resWidth / 2)) * stepSize
  FloatMath(GetRay_halfWidth GetRay_sw_f "/" GetRay_const_2)
  FloatMath(GetRay_distX pixelSizeX "*" GetRay_x_f)
  VecMath(GetRay_left GetRay_leftUnit "*" GetRay_halfWidth)
  VecMath(GetRay_right_0 GetRay_rightUnit "*" GetRay_distX)
  VecMath(GetRay_right GetRay_left "+" GetRay_right_0)

  Float(GetRay_y_f ${y})
  Float(GetRay_rh_f ${resHeight})
  Float(GetRay_sh_f ${sensorHeight})

  # (y - (resHeight / 2)) * stepSize
  FloatMath(GetRay_halfHeight GetRay_sh_f "/" GetRay_const_2)
  FloatMath(GetRay_distY pixelSizeY "*" GetRay_y_f)
  VecMath(GetRay_up ${up} "*" GetRay_halfHeight)
  VecMath(GetRay_down_0 GetRay_downUnit "*" GetRay_distY)
  VecMath(GetRay_down GetRay_up "+" GetRay_down_0)

  VecMath(GetRay_res_0 GetRay_forward "+" GetRay_right)
  VecMath(GetRay_res GetRay_res_0 "+" GetRay_down)

  set(${ret} ${GetRay_res})
endmacro()

FloatMath(pixelSizeX sensorWidth "/" resWidth)
FloatMath(pixelSizeY sensorHeight "/" resHeight)

Vec3(camOrigin 0 0 0)
Vec3(camUp 0 1 0)
Vec3(camForward 0 0 1)
Float(camFocalLength 1)

Vec3(sphereOrigin 0 0 8)
Float(sphereRadius 6)

# 10
set(Render_renderChars " " "." ":" "-" "=" "+" "*" "#" "%" "@")
Float(Render_numRenderChars 10)

set(frame_vert "")
string(APPEND frame_vert "+")
foreach(pixelYInt RANGE 0 ${resWidth})
  string(APPEND frame_vert "-")
endforeach()
string(APPEND frame_vert "+")

message(${frame_vert})

foreach(pixelY RANGE 0 ${resHeight} 2)

  set(rowOut "")
  string(APPEND rowOut "|")

  foreach(pixelX RANGE 0 ${resWidth})
    GetRay(rayDir camOrigin camUp camForward camFocalLength ${pixelX} ${pixelY})
    VecNorm(normRayDir rayDir)

    HitTest(rayHit rayDist camOrigin rayDir sphereOrigin sphereRadius)

    if(${rayHit} EQUAL 1 AND rayDist GREATER 0)
      Float(Render_maxDist 8)
      Float(Render_minDist_0 3)
      Float(Render_const_2 2)
      FloatMath(Render_minDist Render_minDist_0 / Render_const_2)
      FloatMath(Render_distRange Render_maxDist - Render_minDist)

      FloatMath(Render_charIdx_0 rayDist - Render_minDist)
      #message(FATAL_ERROR ${rayDist})
      #message(FATAL_ERROR ${Render_charIdx_0})
      FloatMath(Render_charIdx_1 Render_charIdx_0 / Render_distRange)
      FloatMath(Render_charIdx_2 Render_charIdx_1 * Render_numRenderChars)
      FloatMath(Render_charIdx_3 Render_numRenderChars - Render_charIdx_2)
      math(EXPR Render_charIdx "${Render_charIdx_3} / ${precision}" OUTPUT_FORMAT DECIMAL)
      list(GET Render_renderChars ${Render_charIdx} Render_char)
      string(APPEND rowOut ${Render_char})
    else()
      string(APPEND rowOut " ")
    endif()
  endforeach()

  string(APPEND rowOut "|")

  message(${rowOut})
endforeach()

message(${frame_vert})

message("Success!")