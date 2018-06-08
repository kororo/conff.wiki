
This special wiki page is to organise all features with format of background of the feature, some technical information and examples.

# TODO

## General Stuff

- [ ] Clean up tests 
  - [ ] Use `unittest.subTest()` in longer tests. Should make test output easier to read
  - [ ] Break up large test files into smaller parts that test a single piece of functionality
- [ ] Add documentation using Sphinx

## T1: Multi-languages and unicodes

- [ ] Develop support to accept multi languages and unicodes.
- [ ] Test to verify is required

## T2: Exception and Error

- [ ] Display error/exception with line number/expression that causes
- [ ] Add circular dependencies errors
- [ ] Add test to test circular dependencies, syntax error and runtime errors

## T3: simpleeval options

- [x] Check safety on the evaluator, expose more of its options such as (MAX_STRING)

## T4: Refactor built-in features

- [x] Add options to extend structure in template
- [x] Integrate with Jinja2, template in JSON/YAML as string or file then covert back to object
- [ ] Rearrange current functions to be built-in functions
- [ ] Improve F.extend to allow list to be extended
- [ ] Add options to extend structure in template
- [ ] Integrate with Jinja2, template in JSON/YAML as string or file then covert back to object
- [ ] Separate current functions into built-in and restructure it

## T5: More conff input and output interactions

- [ ] Allow conff to update existing config object
- [ ] Have more converter from/to excel, xml, and JSON


## T6: Implementation for F.template

```python
  p = Parse(names={'test': 1})
  p.load('file.yml')
```

```yml

  # file.yml
  test_1: 1
  test_2:
     # example1: template as string, notice I dont add extra variables, it is seamless names from input (test) and template (test_1)
     F.template: "{{ R.test_1 + test }}"
  test_3:
     # example2: it can load file (borrowing F.inc capabilities), if template_file.txt is {{1 + 2}}
     F.template: F.inc("template_file.txt")
  test_4:
     # example3: this where attaching more complex object (including ur usecase of looping)
     test_4_0: [3, 4]
     F.template: |
       test_4_1: {{ R.test_1 }}
       test_4_2: {{ 1 + 1 }}
       {% for i in R.test_4.test_4_0 %}
        test_4_{{ i }}: i
       {% endfor %}
```

```python
  # result
  {
    test_1: 1,
    test_2: 2,
    test_3: 3,
    test_4: {
      test_4_0: [3, 4],
      test_4_1: 1,
      test_4_2: 2,
      test_4_3: 3,
      test_4_4: 4
    }
  }
```