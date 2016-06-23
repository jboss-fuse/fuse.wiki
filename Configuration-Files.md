# effective files in distributions

## Karaf (zip, tgz)

 - etc/org.ops4j.pax.logging.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/text/etc/org.ops4j.pax.logging.cfg (non-filtered)
 - etc/org.ops4j.pax.url.mvn.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/release/etc/org.ops4j.pax.url.mvn.cfg (non-filtered, -Prelease)
    - karaf/assemblies/apache-karaf/src/main/distribution/snaphost/etc/org.ops4j.pax.url.mvn.cfg (non-filtered, -Psnapshot)
 - etc/system.properties
    - karaf/assemblies/apache-karaf/src/main/distribution/text/etc/system.properties (non-filtered)
 - etc/config.properties
    - karaf/assemblies/apache-karaf/src/main/filtered-resources/etc/config.properties (filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/org.ops4j.pax.logging.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/text/etc/org.ops4j.pax.logging.cfg (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/org.ops4j.pax.url.mvn.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/release/etc/org.ops4j.pax.url.mvn.cfg (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/system.cfg
    - karaf/admin/core/src/main/resources/org/apache/karaf/admin/etc/system.properties (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/config.cfg
    - karaf/assemblies/apache-karaf/src/main/filtered-resources/etc/config.properties (filtered)

## Fabric8 (zip, tgz)

 - etc/org.ops4j.pax.logging.cfg
    - fabric8/fabric/fabric8-karaf/src/main/resources/etc/org.ops4j.pax.url.mvn.cfg (filtered)
 - etc/org.ops4j.pax.url.mvn.cfg
    - fabric8/fabric/fabric8-karaf/src/main/resources/etc/org.ops4j.pax.url.mvn.cfg (filtered)
 - etc/system.properties
    - karaf/assemblies/apache-karaf/src/main/distribution/text/etc/system.properties (non-filtered)
      appended with:
    - fabric8/fabric/fabric8-karaf/src/main/append-resources/common/etc/system.properties (non-filtered)
 - etc/config.properties
    - karaf/assemblies/apache-karaf/src/main/filtered-resources/etc/config.properties (filtered)
      appended with:
    - fabric8/fabric/fabric8-karaf/src/main/append-resources/common/etc/config.properties (non-filtered)
 - fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties
    - fabric8/fabric/fabric8-karaf/src/main/resources/distro/fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties (filtered)
 - fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties#openshift
    - fabric8/fabric/fabric8-karaf/src/main/resources/distro/fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties#openshift (filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/org.ops4j.pax.logging.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/text/etc/org.ops4j.pax.logging.cfg (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/org.ops4j.pax.url.mvn.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/release/etc/org.ops4j.pax.url.mvn.cfg (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/system.cfg
    - karaf/admin/core/src/main/resources/org/apache/karaf/admin/etc/system.properties (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/config.cfg
    - karaf/assemblies/apache-karaf/src/main/filtered-resources/etc/config.properties (filtered)

## Fuse (zip, tgz)

 - etc/org.ops4j.pax.logging.cfg
    - fuse/esb/shared/src/main/resources/etc/org.ops4j.pax.logging.cfg (non-filtered)
 - etc/org.ops4j.pax.url.mvn.cfg
    - fabric8/fabric/fabric8-karaf/src/main/resources/etc/org.ops4j.pax.url.mvn.cfg (filtered)
 - etc/system.properties
    - fuse/esb/esb-assembly/jboss-fuse-karaf/src/main/filtered-resources/etc/system.properties (filtered)
 - etc/config.properties
    - karaf/assemblies/apache-karaf/src/main/filtered-resources/etc/config.properties (filtered)
      appended with:
    - fabric8/fabric/fabric8-karaf/src/main/append-resources/common/etc/config.properties (non-filtered)
      appended with:
    - fuse/esb/shared/src/main/resources/appended-resources/config.properties (non-filtered)
 - fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties
    - fuse/esb/shared/src/main/resources/fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties (non-filtered)
 - fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties#openshift
    - fabric8/fabric/fabric8-karaf/src/main/resources/distro/fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties#openshift (filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/org.ops4j.pax.logging.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/text/etc/org.ops4j.pax.logging.cfg (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/org.ops4j.pax.url.mvn.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/release/etc/org.ops4j.pax.url.mvn.cfg (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/system.cfg
    - karaf/admin/core/src/main/resources/org/apache/karaf/admin/etc/system.properties (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/config.cfg
    - karaf/assemblies/apache-karaf/src/main/filtered-resources/etc/config.properties (filtered)

## A-MQ (zip, tgz)

 - etc/org.ops4j.pax.logging.cfg
    - fuse/mq/mq-assembly/shared/src/main/resources/etc/org.ops4j.pax.logging.cfg (non-filtered)
 - etc/org.ops4j.pax.url.mvn.cfg
    - fabric8/fabric/fabric8-karaf/src/main/resources/etc/org.ops4j.pax.url.mvn.cfg (filtered)
 - etc/system.properties
    - karaf/assemblies/apache-karaf/src/main/distribution/text/etc/system.properties (non-filtered)
      appended with:
    - fabric8/fabric/fabric8-karaf/src/main/append-resources/common/etc/system.properties (non-filtered)
      appended with:
    - fuse/mq/mq-assembly/shared/src/main/resources/snippets/system-mq.properties (non-filtered)
 - etc/config.properties
    - karaf/assemblies/apache-karaf/src/main/filtered-resources/etc/config.properties (filtered)
      appended with:
    - fabric8/fabric/fabric8-karaf/src/main/append-resources/common/etc/config.properties (non-filtered)
      appended with:
    - fuse/mq/mq-assembly/shared/src/main/resources/snippets/config.properties (non-filtered)
 - fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties
    - fabric8/fabric/fabric8-karaf/src/main/resources/distro/fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties (filtered)
 - fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties#openshift
    - fabric8/fabric/fabric8-karaf/src/main/resources/distro/fabric/import/fabric/profiles/karaf.profile/org.ops4j.pax.logging.properties#openshift (filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/org.ops4j.pax.logging.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/text/etc/org.ops4j.pax.logging.cfg (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/org.ops4j.pax.url.mvn.cfg
    - karaf/assemblies/apache-karaf/src/main/distribution/release/etc/org.ops4j.pax.url.mvn.cfg (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/system.cfg
    - karaf/admin/core/src/main/resources/org/apache/karaf/admin/etc/system.properties (non-filtered)
 - system/org/apache/karaf/admin/org.apache.karaf.admin.core/VERSION/org.apache.karaf.admin.core-VERSION.jar!/org/apache/karaf/admin/etc/config.cfg
    - karaf/assemblies/apache-karaf/src/main/filtered-resources/etc/config.properties (filtered)
