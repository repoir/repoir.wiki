Idea for repoir config:

```json
{
	"rules": [
		{
			"rule": "file-exists",
			"config": {
				"uri": "package.json"
			}
		},
		{
			"rule": "package-json-sort",
			"config": {
				"uri": "package.json"
			}
		}
		{
			"rule": "json-schema",
			"config": {
				"uri": "package.json",
				"schema": {
					"type": "object",
					"properties": {
						"dependencies": {
							"type": "object"
						}
					},
					"required": ["dependencies"]
				}
			}
		}
	]
}
```