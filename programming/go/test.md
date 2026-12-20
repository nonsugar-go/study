# Test

- https://go.dev/blog/examples
- https://pkg.go.dev/github.com/google/go-cmp/cmp
- https://pkg.go.dev/reflect#DeepEqual

## Cover

- https://go.dev/blog/cover
- https://dave.cheney.net/2019/05/07/prefer-table-driven-tests

```zsh
go test ./foo -cover
go test ./foo -v -coverprofile=cover.out
go tool cover -func=cover.out
go tool cover -html=./cover.out -o cover.html
```

## Benchmark

- https://gobyexample.com/testing-and-benchmarking
- https://pkg.go.dev/golang.org/x/perf/cmd/benchstat
- https://go.dev/doc/diagnostics

```zsh
go test ./foo -bench=. -benchmem
go test ./foo -bench=BenchmarkSomeFunc -benchmem -memprofile=mem.out
go tool pprof -list SomeFunc mem.out

go test ./foo -bench=BenchmarkSomeFunc -benchmem -count=20 >old.banchmark
go test ./foo -bench=BenchmarkSomeFunc -benchmem -count=20 >new.banchmark
go install golang.org/x/perf/cmd/benchstat@latest
benchstat old.benchmark new.benchmark

go test ./foo -run=TestSomeFunc -race -count=10
```

## Go Fuzzing

- https://go.dev/doc/security/fuzz/
- https://go.dev/doc/tutorial/fuzz

## 標準出力のテスト

- https://zenn.dev/_kazuya/articles/5dd984f95d6fef45b6eb

```go
func TestTui_Title(t *testing.T) {
        oldOut := os.Stdout
        r, w, _ := os.Pipe()
        os.Stdout = w
        title := "タイトルのテスト"
        Title(title)
        _ = w.Close()
        os.Stdout = oldOut
        out, _ := io.ReadAll(r)
        got := string(out)
        if !strings.Contains(got, title) {
                t.Errorf("want %s, but %s", title, got)
        }
}
```

## Testing tools

- https://github.com/inancgumus/awesome-go#testing

### Testify

- https://github.com/stretchr/testify

```zsh
go get github.com/stretchr/testify
```
