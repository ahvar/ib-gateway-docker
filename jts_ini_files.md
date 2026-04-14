# jts.ini Files

## Question

I see `jts.ini.tmpl` is the template (contains placeholders such as `${TIME_ZONE}`). `jts.ini` is the concrete default file (already rendered with `Etc/UTC` in this repo copy). What type of config files are these?

## Answer

They are INI-style settings files for IB Gateway/TWS.

You can tell from the file format itself: they use section headers like `[IBGateway]`, `[Logon]`, and `[Communication]`, followed by `key=value` entries such as `TrustedIPs=127.0.0.1` and `TimeZone=...`. In this repo, `jts.ini.tmpl` is the template version and `jts.ini` is the rendered default example. At startup, the scripts render the template into a real `jts.ini` only if one does not already exist in the chosen settings directory.

## Evidence

- The FAQ says `jts.ini.tmpl` is the template and `jts.ini` is the concrete rendered file, and that startup writes `jts.ini` from the template only when one does not already exist: [RESEARCH_FAQ.md](/Users/arthurvargas/dev/ib-gateway-docker/RESEARCH_FAQ.md#L89)
- The README lists `jts.ini` as the IB Gateway/TWS settings file path and points to the template as the shipped source file: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L278), [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L285)
- The template shows classic INI syntax and includes the `${TIME_ZONE}` placeholder: [image-files/config/ibgateway/jts.ini.tmpl](/Users/arthurvargas/dev/ib-gateway-docker/image-files/config/ibgateway/jts.ini.tmpl#L1)
- The rendered file shows the same structure with a concrete value `TimeZone=Etc/UTC`: [image-files/config/ibgateway/jts.ini](/Users/arthurvargas/dev/ib-gateway-docker/image-files/config/ibgateway/jts.ini#L1)
- The runtime logic writes `jts.ini` from the template only if the file does not already exist: [image-files/scripts/common.sh](/Users/arthurvargas/dev/ib-gateway-docker/image-files/scripts/common.sh#L29)
