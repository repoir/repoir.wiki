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

Another option is:

```json
{
    "rules": [
        {"file-exists": {
            "uri": "package.json"
        }},
        {"package-json-sort": {
            "uri": "package.json"
        }}
        {"json-schema": {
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
        }}
    ]
}
```