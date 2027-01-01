---
id: jmx
title: JMX Management
sidebar_position: 4.7
---

# Managing QFJ Applications With JMX

QuickFIX/J provides FIX engine monitoring and control using standard Java JMX MBeans. You can inspect session state, change sequence numbers and manage connectors without restarting the application.

### QFJ MBeans

The following MBeans are available:
*   `SocketAcceptorAdmin`
*   `SocketInitiatorAdmin`
*   `SessionAdmin`
*   `SessionSettingsAdmin`

### Adding JMX support

JMX support is an optional feature. It is enabled for each initiator or acceptor by using the `JmxExporter` utility class.

```java
Acceptor acceptor = new SocketAcceptor(application, messageStoreFactory, settings, logFactory, messageFactory);

JmxExporter jmxExporter = new JmxExporter();
ObjectName connectorObjectName = jmxExporter.register(acceptor);

acceptor.start();

// Later... if you need to unregister the connector MBean
jmxExporter.getMBeanServer().unregisterMBean(connectorObjectName);
```

By default, `JmxExporter` uses the platform MBean server when available. You can also supply your own `MBeanServer`. Registration does not start a remote listener. Any JMX connector that already serves that MBean server can expose the newly registered MBeans, subject to its access controls.

For local development, run JConsole under the same operating system account as the application and select the local Java process. This requires no remote JMX port.

### Accessing JMX MBeans Remotely

:::warning
Never disable authentication or TLS for remote JMX in production. A client with administrative access can reset or disconnect FIX sessions, change sequence numbers and stop connectors. Even read-only access can reveal sensitive session settings.
:::

Keep remote JMX disabled unless you need it. If you enable it, secure the JVM management agent or your application's JMX connector before accepting connections.

* Authenticate clients and grant only the permissions they need. Use read-only roles for monitoring and reserve write access and operations for trusted administrators.
* Use TLS for the connection and protect the RMI registry. For the JDK management agent, configure certificates and trust stores on both sides and enable `com.sun.management.jmxremote.registry.ssl` and `com.sun.management.jmxremote.ssl.need.client.auth`.
* Restrict network access to both the RMI registry and the connector. The JDK agent uses `com.sun.management.jmxremote.port` for the registry and can use a separate port specified by `com.sun.management.jmxremote.rmi.port` for the connector.

See [Oracle's JMX management guide](https://docs.oracle.com/en/java/javase/21/management/monitoring-and-management-using-jmx-technology.html) for authentication, access control and TLS configuration.

### JMX Notifications

The QFJ JMX `Session` MBean provides notifications related to state change events. The JMX notification type is `quickfix.Session`.

| Event Name | Description |
| :--- | :--- |
| `connect` | Socket connection associated with session |
| `disconnect` | Socket connection disassociated from session |
| `logon` | Session logged on |
| `logout` | Session logged out |
| `missedHeartBeat` | Missed heartbeat (possible dead connection) |
| `heartBeatTimeout`| Second heartbeat missed |
| `refresh` | Session state refreshed from session store |
| `reset` | Session state reset |

### Related JMX Management Tools

JConsole is a convenient tool for accessing JMX MBeans, but there are many other options available:

| Tool | Type | Description |
| :--- | :--- | :--- |
| [VisualVM](https://visualvm.github.io/) | Part of the JDK | Included with the JDK; supports JMX connections. |
| [MX4J](http://mx4j.sourceforge.net/) | Open Source | Includes an HTTP adapter that can be embedded in your QFJ process and accessed through a browser. |
| [MC4J](http://mc4j.org/) | Open Source | A management UI built on the NetBeans platform. |
| [JManage](http://www.jmanage.org/) | Open Source | A web-based management console with alerting and monitoring capabilities, including a command line interface. |
| [WebJMX](http://webjmx.sourceforge.net/) | Open Source | JSP tag library for JMX access. |
