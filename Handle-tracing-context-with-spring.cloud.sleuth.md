## Distributed tracing



## Dependencies

```
implementation("org.springframework.cloud:spring-cloud-starter-sleuth")
implementation("org.springframework.cloud:spring-cloud-starter-zipkin")
```

```
dependencyManagement {
    imports {
        mavenBom("org.springframework.cloud:spring-cloud-dependencies:Hoxton.SR8")
    }
}
```

## Tracing context

### Tracer

**@Bean `Tracer` from `brave.tracer`**

To get the context

```
tracer.currentSpan()?.context()
```