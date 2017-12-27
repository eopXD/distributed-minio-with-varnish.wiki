Reload Varnish by, make sure Varnish is on to use `vanishadm`
```VCL
> varnish_reload_vcl
```
Check log data from Varnish
```VCL
varnishlog -g raw
```
Normalized output
```VCL
> varnishadm -S /etc/varnish/secret -T localhost:6082 backend.list
```
Debug output
```VCL
> varnishadm -S /etc/varnish/secret -T localhost:6082 debug.health
```

If you want to label the probe of a backend server `healthy/sick/auto` by force.

(`auto` means the health status is decided by the probe you defined)
```VCL
> varnishadm -S /etc/varnish/secret -T localhost:6082 backend.set_health [SOME_SERVERNAME] [healthy/sick/auto]
```