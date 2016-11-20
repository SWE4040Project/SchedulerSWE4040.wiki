We'll need to enable SSL on tomcat to properly support authentication, he's how this is done:

1. **Generate a keystore and new certificate**
     * CD into the bin directory of the JDK, type the command `keytool -genkey -alias tomcat -keyalg RSA`
     * IF `keytool command not found`, try 
          * move to java directory (where jre was installed on my server)
           `cd /path/to/jre/location`
          * create ssl certificate with keytool command
           `./keytool -genkey -alias [mypassword] -keyalg [RSA]`
     * You'll be prompted for a password, write it down so you remember it. 
     * You'll then be asked for a bunch of info, you can just hit enter to leave them blank.
     * At the end type 'yes' to confirm, it will ask you for a key password. **YOU HAVE TO USE THE SAME ONE AS ABOVE**

2. **Enable Tomcat SSL connector**
     * In your tomcat server.xml file (Tomcat6.0\conf\server.xml) there will be a block commented out that starts with `<Connector port="8443" protocol="HTTP/1.1"`, uncomment this.
     * Add the parameters `keypass="password"` and `keystore="keystorename"` inside the Connected you just uncommented with the same password you create earlier.
          * The keystore might not be in the path specified by tomcat. In this case, move your generated keystore to the path that tomcat is referencing.


3. **Test it**
     * Add the https port to your Tomcat server, in intellij under `Run Configurations` just add `8443` to the `HTTPs port` field.
     * You should now be able to hit `https://localhost:8443/`