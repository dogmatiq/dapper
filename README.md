<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://dogmatiq.io/res/img/dynamic/repo/dapper/banner/dark.svg">
  <img alt="Dogmatiq dapper" src="https://dogmatiq.io/res/img/dynamic/repo/dapper/banner/light.svg" height="44">
</picture>

Dapper is a pretty-printer for Go values.

[![API reference](https://dogmatiq.io/res/img/dynamic/repo/dapper/badge/docs.svg)](https://pkg.go.dev/github.com/dogmatiq/dapper)
[![Latest version](https://dogmatiq.io/res/img/dynamic/repo/dapper/badge/semver.svg)](https://github.com/dogmatiq/dapper/releases)
[![Build status](https://dogmatiq.io/res/img/dynamic/repo/dapper/badge/build.svg)](https://github.com/dogmatiq/dapper/actions/workflows/ci.yml)
[![Code coverage](https://dogmatiq.io/res/img/dynamic/repo/dapper/badge/coverage.svg)](https://codecov.io/github/dogmatiq/dapper)

</div>

Dapper is not intended to be used directly as a debugging tool, but as a library
for applications that need to describe Go values to humans, such as testing
frameworks.

Some features and design goals include:

- Concise formatting, without type ambiguity
- Deterministic output, useful for generating diffs using standard tools
- A filter system for producing customized output on a per-value basis

## Example

This example renders a basic tree structure. Note that the output only includes
type names where the value's type can not be inferred from the context.

### Code

```go
package main

import (
	"fmt"
	"github.com/dogmatiq/dapper"
)

type TreeNode struct {
	Name     string
	Value    any
	Children []*TreeNode
}

type NodeValue struct{}

func main() {
	v := TreeNode{
		Name: "root",
		Children: []*TreeNode{
			{
				Name:  "branch #1",
				Value: 100,
			},
			{
				Name:  "branch #2",
				Value: NodeValue{},
			},
		},
	}

	dapper.Print(v)
}
```

### Output

```
main.TreeNode{
    Name:     "root"
    Value:    nil
    Children: {
        {
            Name:     "branch #1"
            Value:    int(100)
            Children: nil
        }
        {
            Name:     "branch #2"
            Value:    main.NodeValue{}
            Children: nil
        }
    }
}
```
