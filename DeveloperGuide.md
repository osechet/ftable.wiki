TODO

## Environment configuration

* To avoid to change the link to external javadoc, each time the JDK version changes (OK, it's not so often but I prefer like that), those links are defined with a property in the pom.xml. The property must be set according to the version of JDK.
In the <tt>profiles</tt> section, add:
<pre>
    <profile>
        <id>jdk-1.6</id>
        <activation>
            <jdk>1.6</jdk>
        </activation>
        <properties>
            <javadocLink>http://java.sun.com/javase/6/docs/api</javadocLink>
        </properties>
    </profile>
</pre>

## Deployment

TODO

