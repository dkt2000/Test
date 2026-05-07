# Refactor: Remove `RejectSandboxInProduction` Parameter

## Reason

`RejectSandboxInProduction` was always `true` in practice. We will never run sandbox code in production, making this a business invariant — not a configurable option.

Having it as a parameter adds unnecessary complexity and introduces risk: a misconfiguration could allow sandbox payment events to be processed in production.

---

## Code Change

### Old Code

```csharp
public bool IsPermitted(string? eventEnvironment)
{
    var isPermitted = false;

    var opts = _options.CurrentValue;
    if (opts.RejectSandboxInProduction)
    {
        isPermitted = false;
    }
    else
    {
        var hostInProduction = string.Equals(opts.Environment, Production, StringComparison.OrdinalIgnoreCase);
        var eventIsSandbox = string.Equals(eventEnvironment, Sandbox, StringComparison.OrdinalIgnoreCase);

        isPermitted = !(hostInProduction && eventIsSandbox);
    }

    return isPermitted;
}
```

### New Code

```csharp
public bool IsPermitted(string? eventEnvironment)
{
    var opts = _options.CurrentValue;
    var hostInProduction = string.Equals(opts.Environment, Production, StringComparison.OrdinalIgnoreCase);
    var eventIsSandbox = string.Equals(eventEnvironment, Sandbox, StringComparison.OrdinalIgnoreCase);

    return !(hostInProduction && eventIsSandbox);
}
```

---

## What Changed

| | Old | New |
|---|---|---|
| `RejectSandboxInProduction` flag | Required in `PaymentsOptions` | Removed |
| Logic branches | 2 (`if/else`) | 1 |
| Lines of code | 14 | 6 |
| Risk of misconfiguration | Yes | No |

---

## Takeaway

> If a rule should **always** be enforced, it should be **hardcoded**, not configurable. Configuration is a source of human error — especially in payment systems.
