For when we need to update mondrian library, here is the current pentaho nexus repo info to be included in pom.xml:

```
<repositories>
    <repository>
      <releases>
        <enabled>true</enabled>
        <updatePolicy>always</updatePolicy>
        <checksumPolicy>warn</checksumPolicy>
      </releases>
      <id>pentaho</id>
      <name>Pentaho</name>
      <url>https://nexus.pentaho.org/repository/proxy-pentaho-public-release-group/</url>
    </repository>
    <repository>
      <releases>
        <enabled>true</enabled>
        <updatePolicy>always</updatePolicy>
        <checksumPolicy>warn</checksumPolicy>
      </releases>
      <id>pentaho-3p</id>
      <name>Pentaho</name>
      <url>https://nexus.pentaho.org/repository/proxy-public-3rd-party-release/</url>
    </repository>
  </repositories>
```