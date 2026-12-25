# heap

A priority queue for Foundation programs. The value with the lowest priority leaves first, and
values of the same priority leave in the order they came.

- `Push` adds a value with an `i64` priority and returns a `Ticket`. `Pop` takes the first value
  out and `Peek` shows it with its priority.
- `Change` gives the value of a ticket another priority and `Remove` takes it out, wherever it is.
  Both cost as much as a push. Once its value has left, a ticket finds nothing, even if its place is
  used again.

That is enough for timers, schedulers and shortest paths. For the highest priority first, push
negated priorities.

## Use

```
dependency heap ^0.1.0 registry foundation
```

```foundation
import heap

fn first() String {
    var jobs = heap.New<String>()
    discard jobs.Push("report", 20)
    const urgent = jobs.Push("backup", 30)
    discard jobs.Change(urgent, 5)
    match jobs.Pop() {
        Some(job): job
        None: ""
    }
}
```

The order between two values is proved to be strict: rank first, then turn.

## License

MIT OR Apache-2.0.
