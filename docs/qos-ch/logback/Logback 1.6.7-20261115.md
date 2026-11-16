# Logback 1.6.7

## release on 20261115
## description
## changes
2026-11-14 Release of logback version 1.6.7

• The <code>scan</code> attribute of the <code>&lt;propertiesConfigurator&gt;</code> element, when  

set, now takes precedence over the <code>scan</code> attribute of the top-level  

<code>&lt;configuration&gt;</code> element, in both directions. With <code>scan="true"</code>  

and scanning disabled or unset at the top level, the properties file  

is now actually monitored for changes. Previously, the file was  

added to the watch list but no task ever polled it. The scan period  

is taken from the <code>scanPeriod</code> attribute of the top-level  

<code>&lt;configuration&gt;</code> element. Conversely, with <code>scan="false"</code> and  

<code>scan="true"</code> at the top level, the properties file is no longer  

monitored. Moreover, when several <code>&lt;propertiesConfigurator scan="true"&gt;</code>  

elements are present without top-level scanning, all  

the referenced files are now monitored. Previously, only the last  

one was.

• Two new modules, <em>logback-core-kryo</em> and <em>logback-classic-kryo</em>,  

encode and decode logging events with the <a href="https://github.com/EsotericSoftware/kryo">Kryo 5</a> serialization  

library. <a href="https://logback.qos.ch/manual/encoders.html#KryoEncoder" rel="nofollow"><code>KryoEncoder</code></a> writes <code>ILoggingEvent</code> instances into a  

<strong>compact binary stream</strong> and <code>KryoDecoder</code> reads them back. The  

stream is framed so that the decoder can recover from torn or truncated  

writes, for example after a crash of the application. Both modules require  

Java 11 and ship with JPMS module descriptors, namely <code>ch.qos.logback.core.kryo</code>  

and <code>ch.qos.logback.classic.kryo</code>. See also the relevant documentation  

at <a href="https://logback.qos.ch/manual/encoders.html#KryoEncoder" rel="nofollow">KryoEncoder</a>.

• Added the <code>toBooleanObject(String, Boolean)</code> and  

<code>toLopsidedBooleanObject</code> methods in <code>OptionHelper</code>.

