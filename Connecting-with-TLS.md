# Configuration through Java System Properties
## Overview
Connecting to a TLS protected Daemon socket is possible using the following standard Java properties:
* `javax.net.ssl.trustStore`: path to the trust store against which server certificates are checked.
* `javax.net.ssl.trustStoreType`: type of the trust store.
* `javax.net.ssl.trustStorePassword`: the trust store password.
* `javax.net.ssl.keyStore`: path the client key store, containing the client certificates and private keys.
* `javax.net.ssl.keyStoreType`: type of the client key store.
* `javax.net.ssl.keyStorePassword`: the client key store password.

For more informations about Java Standard system properties and how to use them please check the [JSSE Reference Guide](https://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/JSSERefGuide.html#InstallationAndCustomization).

Those settings are effective for the whole JVM and many APIs (including Java standard libraries) will rely on them to interact with SSL Sockets. They must therefore be used with caution.

For simple setup, it is recommended to use the trust store bundled with your Java installation (located under _${JAVA_HOME}/jre/lib/security/cacerts.jks_).

Client key store are also only useful if you plan to do client authentication. **Note:** the daemon `--tls` flag will only enable server authentication, while `--tls-verify` will enable both, server, and mandatory client verification.

## Configuration example
This sample setup extends the official [tutorial to secure Docker TCP sockets](https://docs.docker.com/engine/security/https/) to configure both server and client TLS authentication.

1. Import Docker CA in default Java trustore file (the certificate alias is for your personal convenience):

    ```bash
keytool -keystore ${JAVA_HOME}/jre/lib/security/cacerts -importcert -alias dockerca -file ca.pem
    ```

2. Setup the client certificate and private key in a PKCS#12 store (you will need to specify a store password):
    ```bash
openssl pkcs12 -export -out store.p12 -inkey key.pem -in cert.pem -certfile ca.pem
    ```

3. Expose the following Java properties to TeamCity:
    ```bash
export TEAMCITY_SERVER_OPTS="${TEAMCITY_SERVER_OPTS} \"-Djavax.net.ssl.keyStore=/path/to/your/store.p12\" \"-Djavax.net.ssl.keyStoreType=pkcs12\" \"-Djavax.net.ssl.keyStorePassword=the password\""
    ```