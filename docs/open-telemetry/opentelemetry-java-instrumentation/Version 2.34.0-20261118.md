# Version 2.34.0

## release on 20261118
## description
## changes
This release targets the OpenTelemetry SDK 1.68.0.

Note that many artifacts have the <code>-alpha</code> suffix attached to their version number, reflecting that they will continue to have breaking changes. Please see <a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/main/VERSIONING.md#opentelemetry-java-instrumentation-versioning">VERSIONING.md</a> for more details.

📈 Enhancements

* Update the OpenTelemetry SDK version to 1.68.0. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21245" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21245/hovercard">#21245</a>)
* Avoid redundant context propagation for executor tasks already wrapped by OpenTelemetry. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21273" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21273/hovercard">#21273</a>)
* Reduce span-context conversions in the Java agent's OpenTelemetry API bridge. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21287" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21287/hovercard">#21287</a>)
* Support Pekko 2.x and Pekko HTTP 2.0 milestones. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21288" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21288/hovercard">#21288</a>)

🛠️ Bug fixes

* Fix lost Apache HttpAsyncClient callbacks when a resolved target address has no explicit port. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21062" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21062/hovercard">#21062</a>)
* Fix <code>@SpanAttribute</code> parameter capture on top-level Kotlin suspend functions. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21180" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21180/hovercard">#21180</a>)
* Fix exceptions and resource leaks when OpenAI chat streams are closed before a finish reason arrives. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21271" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21271/hovercard">#21271</a>)
* Show metric names correctly in JMX metric-selection debug logs. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21272" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21272/hovercard">#21272</a>)
* Finish R2DBC query spans when filtered results complete, fail, or are cancelled. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21274" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21274/hovercard">#21274</a>)
* Preserve Kafka consumer next-offset metadata when wrapping records. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21275" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21275/hovercard">#21275</a>)
* Suppress internal receive spans when dispatching message listeners in Pulsar 4.2.5 and newer. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21275" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21275/hovercard">#21275</a>)
* Fix Pekko HTTP 1.1 server context propagation and prevent context leaks between concurrent Pekko HTTP requests. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21282" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21282/hovercard">#21282</a>, <a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21288" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21288/hovercard">#21288</a>)
* Prevent application context from propagating into HikariCP maintenance tasks. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21283" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21283/hovercard">#21283</a>)
* Fix duplicated Vert.x HTTP server routes in handler chains. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21285" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21285/hovercard">#21285</a>)
* Fix Spring MVC startup failures caused by conflicting Spring versions across Tomcat classloaders. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21286" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21286/hovercard">#21286</a>)
* Prevent Akka HTTP and Pekko HTTP client response futures from hanging when their dispatcher is blocked or rejects callbacks. (<a href="https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/21288" data-hovercard-type="pull_request" data-hovercard-url="/open-telemetry/opentelemetry-java-instrumentation/pull/21288/hovercard">#21288</a>)

🙇 Thank you

This release was possible thanks to the following contributors who shared their brilliant ideas and awesome pull requests:

<a class="user-mention notranslate" data-hovercard-type="organization" data-hovercard-url="/orgs/chatgpt-codex-connector/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/chatgpt-codex-connector">@chatgpt-codex-connector</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/jaydeluca/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/jaydeluca">@jaydeluca</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/laurit/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/laurit">@laurit</a>  

@opentelemetry-pr-dashboard  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/trask/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/trask">@trask</a>  

<a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/zackman0010/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/zackman0010">@zackman0010</a>

