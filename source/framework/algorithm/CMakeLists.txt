### # Instantiate components -------------------------------------------------------
### set(generated_source_files "")
###
### block()
###     set(offset "include/lue/framework/algorithm/component/server")
###     set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/array_partition_io.hpp")
###
###     set(Elements ${LUE_FRAMEWORK_MATERIAL_ELEMENTS})
###     list(TRANSFORM Elements PREPEND "\"")
###     list(TRANSFORM Elements APPEND "\"")
###     list(JOIN Elements ", " Elements)
###
###     generate_template_instantiation(
###         INPUT_PATHNAME
###             "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/array_partition_io.hpp.in"
###         OUTPUT_PATHNAME
###             "${output_pathname}"
###         DICTIONARY
###             '{"Elements":[${Elements}],"ranks":[${LUE_FRAMEWORK_RANKS}]}'
###     )
###
###     list(APPEND generated_source_files "${output_pathname}")
###
###     set(generated_source_files ${generated_source_files} PARENT_SCOPE)
### endblock()
###
### block()
###     set(offset "source/component")
###
###     foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
###         foreach(Element IN LISTS LUE_FRAMEWORK_MATERIAL_ELEMENTS)
###             foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)
###                 string(REPLACE "::" "_" element ${Element})
###
###                 # Instantiate array_partition_io
###                 set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/array_partition_io-${Policies}_${element}.cpp")
###
###                 generate_template_instantiation(
###                     INPUT_PATHNAME
###                         "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/array_partition_io.cpp.in"
###                     OUTPUT_PATHNAME
###                         "${output_pathname}"
###                     DICTIONARY
###                         '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
###                 )
###                 list(APPEND generated_source_files "${output_pathname}")
###             endforeach()
###         endforeach()
###     endforeach()
###
###     set(generated_source_files ${generated_source_files} PARENT_SCOPE)
### endblock()

# / Instantiate components -----------------------------------------------------


add_library(lue_framework_algorithm INTERFACE)
add_library(lue::framework_algorithm ALIAS lue_framework_algorithm)

set_target_properties(lue_framework_algorithm
    PROPERTIES
        EXPORT_NAME framework_algorithm
        VERSION ${LUE_VERSION}
        SOVERSION ${LUE_VERSION_MAJOR}
        DLL_NAME_WITH_SOVERSION TRUE
)

target_sources(lue_framework_algorithm
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS
            include
            ${CMAKE_CURRENT_BINARY_DIR}/include
        FILES
            include/lue
)

target_link_libraries(lue_framework_algorithm
    INTERFACE
        lue::framework_partitioned_array
        lue::framework_partitioned_raster
        lue::framework_partitioned_route
        lue::framework_core
        HPX::hpx
)

lue_install_runtime_libraries(
    TARGETS
        lue_framework_algorithm
)

lue_install_development_libraries(
    TARGETS
        lue_framework_algorithm
)


# Instantiate local operations -------------------------------------------------
set(generated_source_files "")
set(offset "source/local_operation")

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)

                # Instantiate add
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/add-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/add.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # divide
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/divide-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/divide.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate equal_to
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/equal_to-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/equal_to.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate greater_than
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/greater_than-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/greater_than.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate greater_than_equal_to
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/greater_than_equal_to-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/greater_than_equal_to.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate less_than
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/less_than-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/less_than.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate less_than_equal_to
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/less_than_equal_to-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/less_than_equal_to.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate not_equal_to
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/not_equal_to-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/not_equal_to.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate valid
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/valid-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/valid.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate modulus
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/modulus-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/modulus.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate multiply
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/multiply-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/multiply.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate subtract
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/subtract-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/subtract.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate where2
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/where2-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/where2.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","ConditionElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate where3
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/where3-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/where3.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","ConditionElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()


block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS
                LUE_FRAMEWORK_SIGNED_INTEGRAL_ELEMENTS
                LUE_FRAMEWORK_FLOATING_POINT_ELEMENTS
            )
            string(REPLACE "::" "_" element ${Element})

            foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)

                # Instantiate abs
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/abs-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/abs.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate negate
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/negate-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/negate.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS
                LUE_FRAMEWORK_FLOATING_POINT_ELEMENTS
            )
            string(REPLACE "::" "_" element ${Element})

            foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)

                # acos
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/acos-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/acos.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # asin
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/asin-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/asin.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # atan
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/atan-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/atan.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # atan2
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/atan2-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/atan2.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate close_to
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/close_to-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/close_to.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # ceil
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/ceil-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/ceil.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # cos
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/cos-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/cos.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # exp
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/exp-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/exp.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # floor
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/floor-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/floor.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # log
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/log-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/log.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # log10
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/log10-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/log10.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # pow
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/pow-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/pow.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # round
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/round-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/round.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # sin
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/sin-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/sin.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # sqrt
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/sqrt-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/sqrt.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # tan
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/tan-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/tan.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # trunc
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/trunc-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/trunc.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(OutputElement IN LISTS LUE_FRAMEWORK_ELEMENTS)
            string(REPLACE "::" "_" output_element ${OutputElement})

            foreach(InputElement IN LISTS LUE_FRAMEWORK_ELEMENTS)
                string(REPLACE "::" "_" input_element ${InputElement})

                foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)

                    # Instantiate cast
                    set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/cast-${Policies}_${output_element}_${input_element}_${rank}.cpp")

                    generate_template_instantiation(
                        INPUT_PATHNAME
                            "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/cast.cpp.in"
                        OUTPUT_PATHNAME
                            "${output_pathname}"
                        DICTIONARY
                            '{"Policies":"${Policies}","OutputElement":"${OutputElement}","InputElement":"${InputElement}","rank":"${rank}"}'
                    )
                    list(APPEND generated_source_files "${output_pathname}")
                endforeach()
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()

    set(IndexElement ${LUE_FRAMEWORK_INDEX_ELEMENT})
    set(ConditionElement ${LUE_FRAMEWORK_BOOLEAN_ELEMENT})

    string(REPLACE "::" "_" index_element ${IndexElement})
    string(REPLACE "::" "_" condition_element ${ConditionElement})

    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)

            # Instantiate cell_index
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/cell_index-${Policies}_${index_element}_${condition_element}_${rank}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/cell_index.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","IndexElement":"${IndexElement}","ConditionElement":"${ConditionElement}","rank":"${rank}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_INTEGRAL_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)

                # Instantiate logical_and
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/logical_and-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/logical_and.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate logical_exclusive_or
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/logical_exclusive_or-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/logical_exclusive_or.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate logical_inclusive_or
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/logical_inclusive_or-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/logical_inclusive_or.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate logical_not
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/logical_not-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/logical_not.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","BooleanElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","ExpressionElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate unique_id
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/unique_id-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/unique_id.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","ConditionElement":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}","IDElement":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()
# / Instantiate local operations -----------------------------------------------

add_library(lue_framework_local_operation SHARED)
add_library(lue::framework_local_operation ALIAS lue_framework_local_operation)

set_target_properties(lue_framework_local_operation
    PROPERTIES
        EXPORT_NAME framework_local_operation
        VERSION ${LUE_VERSION}
        SOVERSION ${LUE_VERSION_MAJOR}
        DLL_NAME_WITH_SOVERSION TRUE
)

if(WIN32)
    # NOTE: For some reason this is needed to prevent link errors. Can be traced to a call to async with an
    # action involving partition component clients.
    target_compile_definitions(lue_framework_local_operation
        PRIVATE
            HPX_COMPONENT_EXPORTS
    )
endif()

generate_export_header(lue_framework_local_operation
    BASE_NAME LUE_LOCAL_OPERATION
    EXPORT_FILE_NAME include/lue/framework/algorithm/local_operation_export.hpp
)

target_sources(lue_framework_local_operation
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS
            include
            ${CMAKE_CURRENT_BINARY_DIR}/include
        FILES
            include/lue
            ${CMAKE_CURRENT_BINARY_DIR}/include/lue/framework/algorithm/local_operation_export.hpp
    PRIVATE
        ${generated_source_files}
)

target_link_libraries(lue_framework_local_operation
    PUBLIC
        lue::framework_algorithm
)

lue_install_runtime_libraries(
    TARGETS
        lue_framework_local_operation
)

lue_install_development_libraries(
    TARGETS
        lue_framework_local_operation
)


# Instantiate focal operations -------------------------------------------------
set(generated_source_files "")
set(offset "source/focal_operation")

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            # Instantiate focal_maximum
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/focal_maximum-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/focal_maximum.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}","Boolean":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate focal_minimum
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/focal_minimum-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/focal_minimum.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}","Boolean":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate focal_sum
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/focal_sum-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/focal_sum.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}","Boolean":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()


block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_FLOATING_POINT_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            # Instantiate aspect
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/aspect-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/aspect.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate convolve
            set(Weight ${Element})
            set(weight ${element})
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/convolve-${Policies}_${element}_${weight}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/convolve.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}","Weight":"${Weight}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate focal_high_pass
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/focal_high_pass-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/focal_high_pass.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}","Boolean":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate focal_mean
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/focal_mean-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/focal_mean.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}","Boolean":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate gradients
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/gradients-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/gradients.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate slope
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/slope-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/slope.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()


block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_INTEGRAL_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            # Instantiate focal_majority
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/focal_majority-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/focal_majority.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}","Boolean":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()


block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_INTEGRAL_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            # Instantiate focal_diversity
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/focal_diversity-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/focal_diversity.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                '{"Policies":"${Policies}","Count":"${LUE_FRAMEWORK_COUNT_ELEMENT}","Element":"${Element}","Boolean":"${LUE_FRAMEWORK_BOOLEAN_ELEMENT}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()
# /Instantiate focal operations ------------------------------------------------


add_library(lue_framework_focal_operation SHARED)
add_library(lue::framework_focal_operation ALIAS lue_framework_focal_operation)

set_target_properties(lue_framework_focal_operation
    PROPERTIES
        EXPORT_NAME framework_focal_operation
        VERSION ${LUE_VERSION}
        SOVERSION ${LUE_VERSION_MAJOR}
        DLL_NAME_WITH_SOVERSION TRUE
)

if(WIN32)
    # NOTE: For some reason this is needed to prevent link errors. Can be traced to a call to async with an
    # action involving partition component clients.
    target_compile_definitions(lue_framework_focal_operation
        PRIVATE
            HPX_COMPONENT_EXPORTS
    )
endif()

generate_export_header(lue_framework_focal_operation
    BASE_NAME LUE_FOCAL_OPERATION
    EXPORT_FILE_NAME include/lue/framework/algorithm/focal_operation_export.hpp
)

target_sources(lue_framework_focal_operation
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS
            include
            ${CMAKE_CURRENT_BINARY_DIR}/include
        FILES
            include/lue
            ${CMAKE_CURRENT_BINARY_DIR}/include/lue/framework/algorithm/focal_operation_export.hpp
    PRIVATE
        ${generated_source_files}
)

target_link_libraries(lue_framework_focal_operation
    PUBLIC
        lue::framework_algorithm
)

lue_install_runtime_libraries(
    TARGETS
        lue_framework_focal_operation
)

lue_install_development_libraries(
    TARGETS
        lue_framework_focal_operation
)


# Instantiate miscellaneous operations -------------------------------------------------
set(generated_source_files "")
set(offset "source/miscellaneous_operation")

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_ELEMENTS)
            string(REPLACE "std::" "" element ${Element})

            # Instantiate resample
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/resample-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/resample.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            if(NOT Element MATCHES "std::u?int8_t")
                # Instantiate uniform
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/uniform-${Policies}_${element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/uniform.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                foreach(SomeElement IN LISTS LUE_FRAMEWORK_ELEMENTS)
                    string(REPLACE "std::" "" some_element ${SomeElement})

                    # Instantiate uniform with template
                    set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/uniform-${Policies}_${element}_${some_element}.cpp")

                    generate_template_instantiation(
                        INPUT_PATHNAME
                            "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/uniform_template.cpp.in"
                        OUTPUT_PATHNAME
                            "${output_pathname}"
                        DICTIONARY
                            '{"Policies":"${Policies}","Element":"${Element}","SomeElement":"${SomeElement}"}'
                    )
                    list(APPEND generated_source_files "${output_pathname}")
                endforeach()
            endif()

            foreach(SomeElement IN LISTS LUE_FRAMEWORK_ELEMENTS)
                string(REPLACE "std::" "" some_element ${SomeElement})

                # Instantiate array_like
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/array_like-${Policies}_${element}_${some_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/array_like.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","OutputElement":"${Element}","InputElement":"${SomeElement}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()

        foreach(Element IN LISTS LUE_FRAMEWORK_FLOATING_POINT_ELEMENTS)
            string(REPLACE "std::" "" element ${Element})

            # Instantiate normal
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/normal-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/normal.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate open_simplex_noise
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/open_simplex_noise-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/open_simplex_noise.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            foreach(SomeElement IN LISTS LUE_FRAMEWORK_ELEMENTS)
                string(REPLACE "std::" "" some_element ${SomeElement})

                # Instantiate normal with template
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/normal-${Policies}_${element}_${some_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/normal_template.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","SomeElement":"${SomeElement}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()
# /Instantiate miscellaneous operations ----------------------------------------


add_library(lue_framework_miscellaneous_operation SHARED)
add_library(lue::framework_miscellaneous_operation ALIAS lue_framework_miscellaneous_operation)

set_target_properties(lue_framework_miscellaneous_operation
    PROPERTIES
        EXPORT_NAME framework_miscellaneous_operation
        VERSION ${LUE_VERSION}
        SOVERSION ${LUE_VERSION_MAJOR}
        DLL_NAME_WITH_SOVERSION TRUE
)

if(WIN32)
    # NOTE: For some reason this is needed to prevent link errors. Can be traced to a call to async with an
    # action involving partition component clients.
    target_compile_definitions(lue_framework_miscellaneous_operation
        PRIVATE
            HPX_COMPONENT_EXPORTS
    )
endif()

generate_export_header(lue_framework_miscellaneous_operation
    BASE_NAME LUE_MISCELLANEOUS_OPERATION
    EXPORT_FILE_NAME include/lue/framework/algorithm/miscellaneous_operation_export.hpp
)

target_sources(lue_framework_miscellaneous_operation
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS
            include
            ${CMAKE_CURRENT_BINARY_DIR}/include
        FILES
            include/lue
            ${CMAKE_CURRENT_BINARY_DIR}/include/lue/framework/algorithm/miscellaneous_operation_export.hpp
    PRIVATE
        ${generated_source_files}
)

target_link_libraries(lue_framework_miscellaneous_operation
    PUBLIC
        lue::framework_algorithm
)

lue_install_runtime_libraries(
    TARGETS
        lue_framework_miscellaneous_operation
)

lue_install_development_libraries(
    TARGETS
        lue_framework_miscellaneous_operation
)


# Instantiate zonal operations -------------------------------------------------
set(generated_source_files "")

block()
    # Instantiate clump
    set(rank "2")

    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Zone IN LISTS LUE_FRAMEWORK_ZONE_ELEMENTS)
            string(REPLACE "::" "_" zone_element ${Zone})

            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/clump-${Policies}_${zone_element}_${rank}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/clump.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Zone":"${Zone}","rank":"${rank}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    # Instantiate zonal_area
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Zone IN LISTS LUE_FRAMEWORK_ZONE_ELEMENTS)
            string(REPLACE "::" "_" zone_element ${Zone})

            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/zonal_area-${Policies}_${zone_element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/zonal_area.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","Count":"${LUE_FRAMEWORK_COUNT_ELEMENT}","Zone":"${Zone}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_INTEGRAL_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            foreach(Zone IN LISTS LUE_FRAMEWORK_ZONE_ELEMENTS)
                string(REPLACE "::" "_" zone_element ${Zone})

                # Instantiate zonal_diversity
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/zonal_diversity-${Policies}_${element}_${zone_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/zonal_diversity.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Count":"${LUE_FRAMEWORK_COUNT_ELEMENT}","Element":"${Element}","Zone":"${Zone}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate zonal_majority
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/zonal_majority-${Policies}_${element}_${zone_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/zonal_majority.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","Zone":"${Zone}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            foreach(Zone IN LISTS LUE_FRAMEWORK_ZONE_ELEMENTS)
                string(REPLACE "::" "_" zone_element ${Zone})

                # Instantiate zonal_maximum
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/zonal_maximum-${Policies}_${element}_${zone_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/zonal_maximum.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","Zone":"${Zone}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate zonal_minimum
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/zonal_minimum-${Policies}_${element}_${zone_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/zonal_minimum.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","Zone":"${Zone}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate zonal_sum
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/zonal_sum-${Policies}_${element}_${zone_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/zonal_sum.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","Zone":"${Zone}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_FLOATING_POINT_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            foreach(Zone IN LISTS LUE_FRAMEWORK_ZONE_ELEMENTS)
                string(REPLACE "::" "_" zone_element ${Zone})

                # Instantiate zonal_mean
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/zonal_mean-${Policies}_${element}_${zone_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/zonal_mean.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","Zone":"${Zone}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate zonal_normal
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/zonal_normal-${Policies}_${element}_${zone_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/zonal_normal.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","Zone":"${Zone}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate zonal_uniform
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/source/zonal_operation/zonal_uniform-${Policies}_${element}_${zone_element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/source/zonal_operation/zonal_uniform.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","Zone":"${Zone}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()
# /Instantiate zonal operations ------------------------------------------------


add_library(lue_framework_zonal_operation SHARED)
add_library(lue::framework_zonal_operation ALIAS lue_framework_zonal_operation)

set_target_properties(lue_framework_zonal_operation
    PROPERTIES
        EXPORT_NAME framework_zonal_operation
        VERSION ${LUE_VERSION}
        SOVERSION ${LUE_VERSION_MAJOR}
        DLL_NAME_WITH_SOVERSION TRUE
)

if(WIN32)
    # NOTE: For some reason this is needed to prevent link errors. Can be traced to a call to async with an
    # action involving partition component clients.
    target_compile_definitions(lue_framework_zonal_operation
        PRIVATE
            HPX_COMPONENT_EXPORTS
    )
endif()

generate_export_header(lue_framework_zonal_operation
    BASE_NAME LUE_ZONAL_OPERATION
    EXPORT_FILE_NAME include/lue/framework/algorithm/zonal_operation_export.hpp
)

target_sources(lue_framework_zonal_operation
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS
            include
            ${CMAKE_CURRENT_BINARY_DIR}/include
        FILES
            include/lue
            ${CMAKE_CURRENT_BINARY_DIR}/include/lue/framework/algorithm/zonal_operation_export.hpp
    PRIVATE
        ${generated_source_files}
)

target_link_libraries(lue_framework_zonal_operation
    PUBLIC
        lue::framework_algorithm
        lue::framework_global_operation  # unique
)

lue_install_runtime_libraries(
    TARGETS
        lue_framework_zonal_operation
)

lue_install_development_libraries(
    TARGETS
        lue_framework_zonal_operation
)


# Instantiate global operations ------------------------------------------------
set(generated_source_files "")
set(offset "source/global_operation")


block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_INTEGRAL_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)
                # Instantiate unique
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/unique-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/unique.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_INTEGRAL_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)
                # Instantiate all
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/all-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/all.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate any
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/any-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/any.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate none
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/none-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/none.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)
                # Instantiate maximum
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/maximum-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/maximum.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate minimum
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/minimum-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/minimum.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate sum
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/sum-${Policies}_${element}_${rank}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/sum.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"Policies":"${Policies}","Element":"${Element}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(InputElement IN LISTS LUE_FRAMEWORK_INTEGRAL_ELEMENTS)
            string(REPLACE "::" "_" input_element ${InputElement})

            foreach(OutputElement IN LISTS LUE_FRAMEWORK_ELEMENTS)
                string(REPLACE "::" "_" output_element ${OutputElement})

                foreach(rank IN LISTS LUE_FRAMEWORK_RANKS)
                    # Instantiate reclassify
                    set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/reclassify-${Policies}_${input_element}_${output_element}_${rank}.cpp")

                    generate_template_instantiation(
                        INPUT_PATHNAME
                            "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/reclassify.cpp.in"
                        OUTPUT_PATHNAME
                            "${output_pathname}"
                        DICTIONARY
                            '{"Policies":"${Policies}","InputElement":"${InputElement}","OutputElement":"${OutputElement}","rank":"${rank}"}'
                    )
                    list(APPEND generated_source_files "${output_pathname}")
                endforeach()
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()
# / Instantiate global operations ----------------------------------------------


add_library(lue_framework_global_operation SHARED)
add_library(lue::framework_global_operation ALIAS lue_framework_global_operation)

set_target_properties(lue_framework_global_operation
    PROPERTIES
        EXPORT_NAME framework_global_operation
        VERSION ${LUE_VERSION}
        SOVERSION ${LUE_VERSION_MAJOR}
        DLL_NAME_WITH_SOVERSION TRUE
)

if(WIN32)
    # NOTE: For some reason this is needed to prevent link errors. Can be traced to a call to async with an
    # action involving partition component clients.
    target_compile_definitions(lue_framework_global_operation
        PRIVATE
            HPX_COMPONENT_EXPORTS
    )
endif()

generate_export_header(lue_framework_global_operation
    EXPORT_FILE_NAME include/lue/framework/algorithm/global_operation_export.hpp
    BASE_NAME LUE_GLOBAL_OPERATION
)

target_sources(lue_framework_global_operation
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS
            include
            ${CMAKE_CURRENT_BINARY_DIR}/include
        FILES
            include/lue
            ${CMAKE_CURRENT_BINARY_DIR}/include/lue/framework/algorithm/global_operation_export.hpp
    PRIVATE
        ${generated_source_files}
)

target_link_libraries(lue_framework_global_operation
    PUBLIC
        lue::framework_algorithm
)

lue_install_runtime_libraries(
    TARGETS
        lue_framework_global_operation
)

lue_install_development_libraries(
    TARGETS
        lue_framework_global_operation
)


# Instantiate routing operations -----------------------------------------------
set(generated_source_files "")
set(offset "source/routing_operation")


block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)

        if(LUE_FRAMEWORK_WITH_DEVELOPMENT_OPERATIONS)
            # Instantiate accu_info
            string(REPLACE "::" "_" name ${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT})
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/accu_info-${Policies}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/accu_info.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"name:":"${name}","Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endif()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_MATERIAL_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            # Instantiate downstream
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/downstream-${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/downstream.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate upstream
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/upstream-${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/upstream.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_FLOATING_POINT_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            # Instantiate accu
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/accu-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/accu.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"name":"${element}","Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            if(LUE_FRAMEWORK_WITH_DEVELOPMENT_OPERATIONS)
                # Instantiate partial_accu
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/partial_accu-${Policies}_${element}.cpp")

                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/partial_accu.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                        '{"name":"${element}","Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endif()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_FLOATING_POINT_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            # Instantiate accu_capacity
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/accu_capacity-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/accu_capacity.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"name":"${element}","Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate accu_fraction
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/accu_fraction-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/accu_fraction.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate accu_threshold
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/accu_threshold-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/accu_threshold.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"name":"${element}","Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate accu_trigger
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/accu_trigger-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/accu_trigger.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"name":"${element}","Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate d8_flow_direction
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/d8_flow_direction-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/d8_flow_direction.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")

            # Instantiate kinematic_wave
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/kinematic_wave-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/kinematic_wave.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"name":"${element}","Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()


block()
    set(rank "2")

    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(ZoneElement IN LISTS LUE_FRAMEWORK_ZONE_ELEMENTS)
            string(REPLACE "::" "_" zone_element ${ZoneElement})

            foreach(InputElement IN LISTS LUE_FRAMEWORK_ELEMENTS)
                string(REPLACE "::" "_" input_element ${InputElement})

                # Instantiate decreasing_order (global)
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/decreasing_order-global-${Policies}_${input_element}_${zone_element}_${rank}.cpp")
                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/decreasing_order.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                    '{"Policies":"${Policies}","OutputElement":"${ZoneElement}","InputElement":"${InputElement}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")

                # Instantiate decreasing_order (zonal)
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/decreasing_order-zonal-${Policies}_${input_element}_${zone_element}_${rank}.cpp")
                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/decreasing_order.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                    '{"Policies":"${Policies}","ZoneElement":"${ZoneElement}","InputElement":"${InputElement}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(OutputElement IN LISTS LUE_FRAMEWORK_ZONE_ELEMENTS)
            string(REPLACE "::" "_" output_element ${OutputElement})

            foreach(ZoneElement IN LISTS LUE_FRAMEWORK_ZONE_ELEMENTS)
                string(REPLACE "::" "_" zone_element ${ZoneElement})

                # Instantiate first_n
                set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/first_n-${Policies}_${zone_element}_${output_element}_${rank}.cpp")
                generate_template_instantiation(
                    INPUT_PATHNAME
                        "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/first_n.cpp.in"
                    OUTPUT_PATHNAME
                        "${output_pathname}"
                    DICTIONARY
                    '{"Policies":"${Policies}","OutputElement":"${OutputElement}","RouteID":"${ZoneElement}","rank":"${rank}"}'
                )
                list(APPEND generated_source_files "${output_pathname}")
            endforeach()
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()


block()
    foreach(Element IN LISTS LUE_FRAMEWORK_MATERIAL_ELEMENTS)
        string(REPLACE "::" "_" element ${Element})

        # Instantiate channel_material
        set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/channel_material-${element}.cpp")

        generate_template_instantiation(
            INPUT_PATHNAME
                "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/channel_material.cpp.in"
            OUTPUT_PATHNAME
                "${output_pathname}"
            DICTIONARY
                '{"name":"${element}","Element":"${Element}"}'
        )
        list(APPEND generated_source_files "${output_pathname}")
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

# block()
#     foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
#         foreach(Element IN LISTS LUE_FRAMEWORK_ELEMENTS)
#             string(REPLACE "::" "_" element ${Element})
#
#             # Instantiate downstream
#             set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/downstream-${element}.cpp")
#
#             generate_template_instantiation(
#                 INPUT_PATHNAME
#                     "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/downstream.cpp.in"
#                 OUTPUT_PATHNAME
#                     "${output_pathname}"
#                 DICTIONARY
#                     '{"Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
#             )
#             list(APPEND generated_source_files "${output_pathname}")
#         endforeach()
#     endforeach()
#
#     set(generated_source_files ${generated_source_files} PARENT_SCOPE)
# endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        foreach(Element IN LISTS LUE_FRAMEWORK_FLOATING_POINT_ELEMENTS)
            string(REPLACE "::" "_" element ${Element})

            # Instantiate downstream_distance
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/downstream_distance-${Policies}_${element}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/downstream_distance.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                    '{"Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${Element}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endforeach()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()

block()
    foreach(Policies IN LISTS LUE_FRAMEWORK_ALGORITHM_POLICIES)
        if(LUE_FRAMEWORK_WITH_DEVELOPMENT_OPERATIONS)
            # Instantiate inflow_count
            set(output_pathname "${CMAKE_CURRENT_BINARY_DIR}/${offset}/inflow_count-${Policies}.cpp")

            generate_template_instantiation(
                INPUT_PATHNAME
                    "${CMAKE_CURRENT_SOURCE_DIR}/${offset}/inflow_count.cpp.in"
                OUTPUT_PATHNAME
                    "${output_pathname}"
                DICTIONARY
                '{"Policies":"${Policies}","FlowDirectionElement":"${LUE_FRAMEWORK_FLOW_DIRECTION_ELEMENT}","Element":"${LUE_FRAMEWORK_SMALL_COUNT_ELEMENT}"}'
            )
            list(APPEND generated_source_files "${output_pathname}")
        endif()
    endforeach()

    set(generated_source_files ${generated_source_files} PARENT_SCOPE)
endblock()
# / Instantiate routing operations ---------------------------------------------


add_library(lue_framework_routing_operation SHARED)
add_library(lue::framework_routing_operation ALIAS lue_framework_routing_operation)

set_target_properties(lue_framework_routing_operation
    PROPERTIES
        EXPORT_NAME framework_routing_operation
        VERSION ${LUE_VERSION}
        SOVERSION ${LUE_VERSION_MAJOR}
        DLL_NAME_WITH_SOVERSION TRUE
)

if(WIN32)
    # NOTE: For some reason this is needed to prevent link errors. Can be traced to a call to async with an
    # action involving partition component clients.
    target_compile_definitions(lue_framework_routing_operation
        PRIVATE
            HPX_COMPONENT_EXPORTS
    )
endif()

generate_export_header(lue_framework_routing_operation
    BASE_NAME LUE_ROUTING_OPERATION
    EXPORT_FILE_NAME include/lue/framework/algorithm/routing_operation_export.hpp
)

target_sources(lue_framework_routing_operation
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS
            include
            ${CMAKE_CURRENT_BINARY_DIR}/include
        FILES
            include/lue
            ${CMAKE_CURRENT_BINARY_DIR}/include/lue/framework/algorithm/routing_operation_export.hpp
    PRIVATE
        ${generated_source_files}
        source/routing_operation/component_module.cpp
        source/routing_operation/channel.cpp
        source/routing_operation/walk/cell_counter.cpp
)

target_include_directories(lue_framework_routing_operation
    PUBLIC
        $<TARGET_PROPERTY:lue::framework_io,INCLUDE_DIRECTORIES>
)

target_link_libraries(lue_framework_routing_operation
    PRIVATE
        HPX::component
    PUBLIC
        lue::framework_algorithm
        HPX::iostreams_component
)

lue_install_runtime_libraries(
    TARGETS
        lue_framework_routing_operation
)

lue_install_development_libraries(
    TARGETS
        lue_framework_routing_operation
)

# ------------------------------------------------------------------------------

if(LUE_WITH_EXAMPLES)
    add_subdirectory(example)
endif()

if(LUE_BUILD_TESTS)
    add_subdirectory(test)
endif()
