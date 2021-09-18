## Breaking changes

### org.eclipse.persistence.core
* org.eclipse.persistence.session.Record renamed to org.eclipse.persistence.session.DataRecord

### org.eclipse.persistence.moxy
* `jaxb.properties` are no longer supported, to create `DynamicJAXBContext`, use:
```
JAXBContext.newInstance(contextpath, classLoader, Map.of(JAXBContextProperties.MOXY_FACTORY, JAXBContextProperties.Factory.DYNAMIC));
```

### org.eclipse.persistence.jpars
* removed legacy unversioned REST resources, if needed, use `V1` instead of the default `V2`