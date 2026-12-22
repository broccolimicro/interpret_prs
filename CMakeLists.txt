# This module is included by the Bok root build.
set(sources
    interpret_prs/export.cpp
    interpret_prs/import.cpp
)
add_library(bok_interpret_prs STATIC ${sources})
target_include_directories(bok_interpret_prs PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_interpret_prs PUBLIC bok_prs bok_boolean bok_interpret_boolean bok_parse_bok bok_parse_prs bok_parse_spice bok_parse_dot bok_parse_expression bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources)
    if(test_sources)
        add_executable(bok_interpret_prs_test ${test_sources})
        target_include_directories(bok_interpret_prs_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_interpret_prs_test PRIVATE bok_interpret_prs bok_prs bok_boolean bok_interpret_boolean bok_parse_bok bok_parse_prs bok_parse_spice bok_parse_dot bok_parse_expression bok_parse bok_common GTest::gtest_main)
        add_test(NAME interpret_prs COMMAND bok_interpret_prs_test)
    endif()
endif()
