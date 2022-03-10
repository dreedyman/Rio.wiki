The Rio framework provides the ability to encapsulate the control and monitoring of external services. Service control adapters represent applications/services, adding network wide visibility and control. Using this approach, we can attach monitoring, metering and SLA control to existing applications.

This section discusses how to declaratively attach SLA behavior in an opstring for an external service.

For this example we will use the Tomcat deployment (as described in the Tomcat example).

```groovy
import org.rioproject.config.Constants

deployment(name: 'Tomcat Deploy') {
    /* Configuration for the discovery group that the service should join.
     * This first checks if the org.rioproject.groups property is set, if not
     * the user name is used */
    groups System.getProperty(Constants.GROUPS_PROPERTY_NAME, System.getProperty('user.name'))

    serviceExec(name: 'Tomcat') {

        /*
         * This declaration will remove the downloaded Tomcat distribution
         * when the Tomcat service is terminated (undeployed and/or
         * administratively stopped using Rio).
         *
         * If you want to keep the installed software (rather than overwrite
         * it each time), modify the declaration below to include:
         *
         * overwrite: 'no', removeOnDestroy: false
         */
        software(name: 'Tomcat', version: '9.0.36', removeOnDestroy: true) {
            install source: 'https://downloads.apache.org/tomcat/tomcat-9/v9.0.43/bin/apache-tomcat-9.0.43.zip',
                    target: 'tomcat',
                    unarchive: true
            postInstall(removeOnCompletion: false) {
                if (!System.properties['os.name'].toLowerCase().contains('windows')) {
                    execute command: '/bin/chmod +x ${rio.home}/system/external/tomcat/apache-tomcat-9.0.43/bin/*sh'
                }
            }
        }

        if (System.properties['os.name'].toLowerCase().contains('windows')) {
            execute(inDirectory: 'bin', command: 'catalina.bat run') {
                environment {
                    property name: "CATALINA_OPTS", value: "-Dcom.sun.management.jmxremote"
                }
            }
        } else {
            execute(inDirectory: 'bin', command: 'catalina.sh run') {
                environment {
                    property name: "CATALINA_OPTS", value: "-Dcom.sun.management.jmxremote"
                }
            }
        }

        sla(id:'ThreadPool', high: 100) {
            policy type: 'notify'
            monitor name: 'Tomcat Thread Pool',
                    objectName: "Catalina:type=ThreadPool,name=\"http-nio-8080\"",
                    attribute: 'currentThreadsBusy', period: 5000
        }

        maintain 1
    }
}
```

The opstring above declares that Rio activate an instance of Tomcat. If the software does not exist on the target compute resource it will be installed, and upon service removal, the installed artifacts removed.

From an SLA perspective, Rio will use the [JMX Attach API](https://docs.oracle.com/javase/6/docs/technotes/guides/attach/index.html) to connect to the co-located JVM, and query the Thread Pool attribute every 5 seconds.

If the Thread Pool exceeds 100, a SLAThresholdEvent is sent to all subscribed consumers. To include different behavior, the policy type can be changed to scaling or even relocation (sometimes a relocating policy handler only makes sense given what you are observing, disk space may make sense in that case).