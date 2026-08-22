# Sensible

Simple, ergonomic helpers for everyday Go: `Result` / `Option` types, fluent chains, and string utilities.

## Install

```bash
go get github.com/dominionthedev/sensible@v0.0.1
```

## Packages

### `types` — Result & Option

Safe error handling and optional values without the usual `if err != nil` noise when you want composition.

```go
import "github.com/dominionthedev/sensible/types"

res := types.Ok(10)
doubled := types.MapResult(res, func(x int) int { return x * 2 })
fmt.Println(doubled.Unwrap()) // 20

opt := types.Some(42)
fmt.Println(opt.Filter(func(x int) bool { return x > 10 }).UnwrapOr(0)) // 42
```

### `chains` — fluent composition

```go
import "github.com/dominionthedev/sensible/chains"

result := chains.New("  hello  ").
    Map(strings.TrimSpace).
    Map(strings.ToUpper).
    Value()
// "HELLO"
```

### `strings` — common string helpers

```go
import "github.com/dominionthedev/sensible/strings"

slug := strings.Slugify("Hello World!", "-") // "hello-world"
snake := strings.ToSnake("HelloWorld")       // "hello_world"
pascal := strings.ToPascal("hello_world")    // "HelloWorld"
```

## Development

```bash
go test ./...
go test -race ./...
```

## License

MIT
