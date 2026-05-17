# FISH Templates

These snippets are conceptual starting points. Verify exact object names and syntax against the installed Itasca version and official examples.

```fish
fish define monitor_disp
  ; Example monitoring point placeholder
  global disp_y = gp.disp.y(gp.near(0,10,0))
end
```

```fish
fish define monitor_unbalanced
  ; Track equilibrium quality if the selected program exposes the value used here.
  global ub = mech.unbal
end
```

```fish
fish define export_history
  ; Add project-specific history export logic here.
end
```
