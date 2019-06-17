## Test Configuration

### Schema
```yaml
configuration:
    type: object
    required:
        - task_configurations
        - categories
    properties:
        task_configurations:
            type: array
            items:
                $ref: '#/task_configuration'
        categories:
            type: array
            items:
                $ref: '#/category'
            
task_configuration:
    type: object
    required:
        - type
        - enabled
    properties:
        type:
            type: string
            enum: [similarity, analogy, neighborhood, outlier_detection]
        enabled:
            type: boolean            

category:
    type: object
    required:
        - name
        - enabled
        - tasks
        - categories
    properties:
        name:
            type: string
        enabled:
            type: boolean
        tasks:
            type: array
            items:
                $ref: '#/task'
        categories:
            type: array
            items:
                $ref: '#/category'

task:
    type: object
    required:
        - name
        - type
        - metric
        - test_set
    properties:
        name:
            type: string
        type:
            type: string
            enum: [similarity, analogy, neighborhood, outlier_detection]
        metric:
            type: string
            enum: [cosine, euclidean]
        test_set:
            type: string
            description: Path to local test-set file.
```

### Example

```yaml
configuration:
    task_configurations:
        - task_configuration: 
            type: similarity
            enabled: true
        - task_configuration:
            type: analogy
            enabled: true
        - task_configuration:
            type: neighborhood
            enabled: false
        - task_configuration:
            type: outlier_detection
            enabled: true
    categories:
        - category:
            name: Geography
            enabled: true
            tasks:
                - task:
                    name: is_conutry_similar_cosine
                    type: similarity
                    metric: cosine
                    test_set: is_conutry_similar/data.csv
                - task:
                    name: is_conutry_similar_euclidean
                    type: similarity
                    metric: euclidean
                    test_set: is_conutry_similar/data.csv
                - task:
                    name: is_capital_of
                    type: analogy
                    metric: cosine
                    test_set: is_capital_of/data.csv
            categories:
                - category:
                    name: Europe
                    enabled: false
                    tasks:
                        - task:
                            name: is_capital_of
                            type: neighborhood
                            metric: euclidean
                            test_set: is_capital_of/data.csv
                    categories:
                - category:
                    name: North_America
                    enabled: true
                    tasks:
                        - task:
                            name: is_capital_of
                            type: outlier_detection
                            metric: cosine
                            test_set: is_capital_of/data.csv
                    categories:
        - category:
            name: Food
            enabled: false
            tasks:
            categories:
                - category:
                    name: Meat
                    enabled: true
                    tasks:
                        - task:
                            name: is_similar_food
                            type: similarity
                            metric: euclidean
                            test_set: food/data.csv
                    categories:
```

## Test Sets

### Similarity

Schema:
```
a [:string], b [:string], is_similar [:boolean]
```

Example:
```
cake, muffin, true
car, tree, false
```

### Analogy

Schema:
```
a [:string], b [:string]
```

Example:
```
Berlin, Germany
Paris, France
```

### Neighborhood

Schema:
```
a [:string], group_id [:int], is_similar [:boolean]
```

Example:
```
cake, 1, true
muffing, 1, true
car, 2, false
tree, 2, false
```

### Outlier Detection

Schema:
```
a [:string], group_id [:int], is_outlier [:boolean]
```

Example:
```
cake, 1, false
muffin, 1, false
car, 1, true
```

## Linking

Schema:
```
embedding_label [:string], knowledgebase_id [:string]
```

Example:
```
*_entity_angela_merkel, wd:Q567
```