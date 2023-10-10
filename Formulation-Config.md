## Formulation Configuration
A **formulation** is comprised of a model name, initial parameters, and configuration options. Semantically, each formulation is either a recipe on top of a *single* BMI model, or an arbitrary set of BMI models (i.e. *multi*-BMI). As such, there are two possible representations for a **formulation configuration**.

<details>
<summary><strong>Single-BMI Formulation JSON</strong></summary>
	
```jsonc
// <ref: single-bmi>
{
	"name": "bmi_c++" | "bmi_c" | "bmi_fortran" | "bmi_python",
	"params": {
		"model_type_name": "string",
		"library_file": "string",
		"init_config": "string",
		"allow_exceed_end_time": true | false,
		"main_output_variable": "string",
		"uses_forcing_file": true | false,
		"model_params": {
			"<model-variable>": "<value>"
		},
		"variables_names_map": {
			"<new_name>": "<old_name>"
		}
	}
}
```

- `name`: An enumerator representing the BMI type of the underlying model for this formulation.
- `params`:
    - `model_type_name`:
    - `library_file`:
    - `init_config`:
    - `allow_exceed_end_time`:
    - `main_output_variable`:
    - `uses_forcing_file`:
    - `model_params`:
    - `variables_names_map`:
	
</details>

<details>
<summary><strong>Multi-BMI Formulation JSON</strong></summary>

```jsonc
// <ref: multi-bmi>
{
	"name": "bmi_multi",
	"params": {
	    "model_type_name": "",
	    "allow_exceed_end_time": bool,
	    "main_output_variable": "",
	    "modules": [
		    // <ref: single-bmi>...
	    ]
	}
}
```

</details>

### Dynamic BMI Loading
Model engine enforces a common interface for usable models by requiring the use of CSDMS's [Basic Model Interface](https://csdms.colorado.edu/wiki/BMI) as a means of interfacing to models across various programming languages. Moreover, we emplace certain [conventions](#) on top of the BMI in order to enable dynamic shared library loading, so that model engine can use different models at run-time without recompiling.  

> :small_blue_diamond: **Note**:
> For more information on the requirements and usage of models, please refer to the [BMI conventions documentation](#).

This representation of work aims to align with the overarching goal of model engine, and the NextGen Framework as a whole, of *hetereogenous modeling*, such that different types of work can be applied to units of work on an individual basis.
