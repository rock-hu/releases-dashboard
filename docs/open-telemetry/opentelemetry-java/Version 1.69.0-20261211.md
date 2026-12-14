# Version 1.69.0

## release on 20261211
## description
## changes
API

* Stabilize <code>DeclarativeConfigProperties</code> and <code>DeclarativeConfigException</code> in <code>io.opentelemetry.api.config</code> (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8981" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8981/hovercard">#8981</a>)
* Avoid excessive logging and exception allocation when extracting malformed baggage headers (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9125" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9125/hovercard">#9125</a>)

Incubating

* Add experimental context-scoped attributes with opt-in SDK support for spans, metrics, and logs (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8947" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8947/hovercard">#8947</a>)
* Handle non-string keys in <code>CaseInsensitiveMap.get()</code> (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9003" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9003/hovercard">#9003</a>)

Extensions

* Trace propagators: Avoid logging malformed Jaeger header contents and allocating exceptions for invalid flags (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9063" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9063/hovercard">#9063</a>)
* Trace propagators: Avoid unnecessary allocations in B3 multi-header extraction (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9069" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9069/hovercard">#9069</a>)

SDK

* Use per-instance IDs for span processors, log record processors, and metric readers in SDK self-observability metrics (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9017" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9017/hovercard">#9017</a>)
* Add experimental process context sharing on Linux with Java 25+ (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8718" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8718/hovercard">#8718</a>)
* Include an experimental <code>telemetry.sdk</code> entity in the default resource (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8927" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8927/hovercard">#8927</a>)

Traces

* Add <code>SpanProcessor.noop()</code> to create and record spans without exporting them (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9004" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9004/hovercard">#9004</a>)
* Isolate nonfatal failures in span processor callbacks (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9022" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9022/hovercard">#9022</a>)
* Clarify that composite span processors select callbacks at creation time (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9079" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9079/hovercard">#9079</a>)
* Preserve an invalid parent's <code>TraceState</code> when sampling a root span (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9071" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9071/hovercard">#9071</a>)

Metrics

* Fix start timestamps for dynamically created instruments so they do not predate instrument creation (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8992" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8992/hovercard">#8992</a>)
* Avoid retaining context class loaders in callback registrations (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9045" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9045/hovercard">#9045</a>)
* Add experimental opt-in instrument advice and view enabled configuration (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8979" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8979/hovercard">#8979</a>)
* Use API usage logging for invalid instrument names and histogram bucket boundaries advice (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9063" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9063/hovercard">#9063</a>)

Exporters

* OTLP: Reject malformed numeric <code>Retry-After</code> values (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9019" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9019/hovercard">#9019</a>)
* OTLP: Count data points instead of metric objects in metric exporter health metrics (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9016" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9016/hovercard">#9016</a>)
* OTLP: Fail fast in JDK and managed-channel gRPC senders for endpoint hosts that <code>java.net.URI</code> cannot parse (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8856" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8856/hovercard">#8856</a>)
* OTLP: Throttle HTTP response-body read warnings and move exception details to <code>FINE</code> logging (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9063" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9063/hovercard">#9063</a>)
* Prometheus: Do not promote resource attributes when declarative <code>resource_constant_labels</code> is empty (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9015" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9015/hovercard">#9015</a>)
* OTLP: Retry HTTP 408 responses (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9092" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9092/hovercard">#9092</a>)
* OTLP: Cache UTF-8 encoded metric metadata (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9033" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9033/hovercard">#9033</a>)
* OTLP: Close the <code>GZIPInputStream</code> wrapper when reading JDK HTTP sender responses (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9080" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9080/hovercard">#9080</a>)

Extensions

* <strong>BREAKING</strong> Declarative config: Change <code>DeclarativeConfigResult.getSdk()</code> to return <code>OpenTelemetrySdk</code> instead of <code>ExtendedOpenTelemetrySdk</code>, and make the API incubator dependency optional (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9038" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9038/hovercard">#9038</a>)
* Declarative config: Stabilize the <code>ComponentProvider</code> SPI and clarify resource detector lookup (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8981" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8981/hovercard">#8981</a>, <a href="https://github.com/open-telemetry/opentelemetry-java/pull/9101" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9101/hovercard">#9101</a>)
* Declarative config: Make YAML parsing and model mapping pluggable, with default SnakeYAML Engine 2 and Jackson 2 adapters (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8983" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8983/hovercard">#8983</a>)
* Jaeger remote sampler: Keep the current sampler when the sampling strategy is unchanged (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/8946" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/8946/hovercard">#8946</a>)
* Autoconfigure: Support <code>otel.traces.exporter=noop</code> and a declarative <code>noop</code> span processor to create spans without exporting them (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9004" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9004/hovercard">#9004</a>)
* Incubator: Reject invalid ratios in <code>ComposableSampler.probability()</code> (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9056" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9056/hovercard">#9056</a>)
* Autoconfigure: Support <code>otel.metric.export.timeout</code> and declarative periodic metric reader export timeouts (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9090" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9090/hovercard">#9090</a>)
* Declarative config: Fix numeric array attribute parsing (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9099" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9099/hovercard">#9099</a>)
* Autoconfigure: Attach a shared <code>SdkResourceProvider</code> in autoconfigure and declarative configuration (<a href="https://github.com/open-telemetry/opentelemetry-java/pull/9060" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java/pull/9060/hovercard">#9060</a>)

🙇 Thank you

This release was possible thanks to the following contributors who shared their brilliant ideas and awesome pull requests:

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/adityad171/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/adityad171">@adityad171</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/anuraaga/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/anuraaga">@anuraaga</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/ash-thakur-rh/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ash-thakur-rh">@ash-thakur-rh</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/breedx-splk/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/breedx-splk">@breedx-splk</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/brunobat/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/brunobat">@brunobat</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/dashpole/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/dashpole">@dashpole</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/DevyanshMalhotra/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/DevyanshMalhotra">@DevyanshMalhotra</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Dhruvraj-Rana/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Dhruvraj-Rana">@Dhruvraj-Rana</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Eliot5566/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Eliot5566">@Eliot5566</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/eminfikret/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/eminfikret">@eminfikret</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/goutamadwant/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/goutamadwant">@goutamadwant</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/hitkall/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/hitkall">@hitkall</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/ivoanjo/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ivoanjo">@ivoanjo</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/jack-berg/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/jack-berg">@jack-berg</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/jameyg42/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/jameyg42">@jameyg42</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/jaydeluca/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/jaydeluca">@jaydeluca</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/jhalliday/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/jhalliday">@jhalliday</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/jkwatson/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/jkwatson">@jkwatson</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/JnRouvignac/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/JnRouvignac">@JnRouvignac</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/JoeCqupt/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/JoeCqupt">@JoeCqupt</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/konradodwrot/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/konradodwrot">@konradodwrot</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/laurit/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/laurit">@laurit</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/liotur/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/liotur">@liotur</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/NithinU2802/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/NithinU2802">@NithinU2802</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/noxlys/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/noxlys">@noxlys</a>  

@opentelemetry-pr-dashboard  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/overmeulen/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/overmeulen">@overmeulen</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/P44-code/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/P44-code">@P44-code</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/psx95/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/psx95">@psx95</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/rooks-ns/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/rooks-ns">@rooks-ns</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/shakuzen/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/shakuzen">@shakuzen</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/thswlsqls/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/thswlsqls">@thswlsqls</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/TimurRakhmatullin86/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/TimurRakhmatullin86">@TimurRakhmatullin86</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/trask/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/trask">@trask</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/ultramancode/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/ultramancode">@ultramancode</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/zeitlinger/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/zeitlinger">@zeitlinger</a>

