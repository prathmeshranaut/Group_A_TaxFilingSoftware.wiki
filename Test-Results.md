# Test Output

To run the tests. You can do either of the following:

```
make tests
```

or 

```
make test 
build/tax_test
```

*Note* If you are on Windows append `.exe` after the executable. 

The test results are written to `test.log` file. 

Here is the content of test.log file after release 2.
```
test/src/input_new_taxfile.c:14:test_input_basic_details_aborts_if_root_passed_is_null:PASS
test/src/input_new_taxfile.c:15:test_input_basic_details_details_add_primary_address_key_to_json:PASS
test/src/input_new_taxfile.c:16:test_input_basic_details_details_correctly_and_returns:PASS
test/src/input_new_taxfile.c:17:test_input_basic_details_correctly_adds_value_for_fields:PASS
-----------------------
4 Tests 0 Failures 0 Ignored 
OK
test/src/t4.c:26:test_input_t4_details_aborts_if_root_passed_is_null:PASS
test/src/t4.c:27:test_input_t4_details_add_t4_key_to_json:PASS
test/src/t4.c:28:test_input_t4_details_correctly_increases_array_size:PASS
test/src/t4.c:29:test_input_t4_details_correctly_and_returns:PASS
test/src/t4.c:30:test_input_t4_details_correctly_adds_value_for_fields:PASS
test/src/t4.c:31:test_input_t4_details_incorrectly_retries_3_times:PASS
-----------------------
6 Tests 0 Failures 0 Ignored 
OK
test/src/primary_residence.c:40:test_input_primary_address_aborts_if_root_passed_is_null:PASS
test/src/primary_residence.c:41:test_input_primary_address_details_add_primary_address_key_to_json:PASS
test/src/primary_residence.c:42:test_input_primary_address_details_correctly_and_returns:PASS
test/src/primary_residence.c:43:test_input_primary_address_correctly_adds_value_for_fields:PASS
-----------------------
4 Tests 0 Failures 0 Ignored 
OK
test/src/entry_status.c:52:test_input_entry_status_aborts_if_root_passed_is_null:PASS
test/src/entry_status.c:53:test_input_entry_status_details_add_entry_status_key_to_json:PASS
test/src/entry_status.c:54:test_input_entry_status_details_correctly_and_returns:PASS
test/src/entry_status.c:55:test_input_entry_status_correctly_adds_value_for_fields:PASS
-----------------------
4 Tests 0 Failures 0 Ignored 
OK
test/src/maritial_status.c:64:test_input_maritial_status_aborts_if_root_passed_is_null:PASS
test/src/maritial_status.c:65:test_input_maritial_status_details_add_maritial_status_key_to_json:PASS
test/src/maritial_status.c:66:test_input_maritial_status_details_correctly_and_returns:PASS
test/src/maritial_status.c:67:test_input_maritial_status_correctly_adds_value_for_fields:PASS
-----------------------
4 Tests 0 Failures 0 Ignored 
OK
test/src/world_income.c:76:test_input_world_income_aborts_if_root_passed_is_null:PASS
test/src/world_income.c:77:test_input_world_income_details_add_world_income_key_to_json:PASS
test/src/world_income.c:78:test_input_world_income_details_correctly_and_returns:PASS
test/src/world_income.c:79:test_input_world_income_correctly_adds_value_for_fields:PASS
-----------------------
4 Tests 0 Failures 0 Ignored 
OK
test/src/mailing_details.c:88:test_input_mailing_address_aborts_if_root_passed_is_null:PASS
test/src/mailing_details.c:89:test_input_mailing_address_details_add_primary_address_key_to_json:PASS
test/src/mailing_details.c:90:test_input_mailing_address_details_correctly_and_returns:PASS
test/src/mailing_details.c:91:test_input_mailing_address_correctly_adds_value_for_fields:PASS
-----------------------
4 Tests 0 Failures 0 Ignored 
OK
test/src/t2202.c:99:test_input_t2202_details_aborts_if_root_passed_is_null:PASS
test/src/t2202.c:100:test_input_t2202_details_add_t2202_key_to_json:PASS
test/src/t2202.c:101:test_input_t2202_details_correctly_and_returns:PASS
test/src/t2202.c:102:test_input_t2202_details_correctly_adds_value_for_fields:PASS
-----------------------
4 Tests 0 Failures 0 Ignored 
OK
test/src/spouse_details.c:111:test_input_spouse_details_aborts_if_root_passed_is_null:PASS
test/src/spouse_details.c:112:test_input_spouse_details_add_spouse_key_to_json:PASS
test/src/spouse_details.c:113:test_input_spouse_details_correctly_and_returns:PASS
test/src/spouse_details.c:114:test_input_spouse_details_correctly_adds_value_for_fields:PASS
-----------------------
4 Tests 0 Failures 0 Ignored 
OK
test/src/dependent_details.c:122:test_input_dependent_details_aborts_if_root_passed_is_null:PASS
test/src/dependent_details.c:123:test_input_dependent_details_add_dependent_key_to_json:PASS
test/src/dependent_details.c:124:test_input_dependent_details_correctly_and_returns:PASS
test/src/dependent_details.c:125:test_input_dependent_details_correctly_adds_value_for_fields:PASS
-----------------------
4 Tests 0 Failures 0 Ignored 
OK
```