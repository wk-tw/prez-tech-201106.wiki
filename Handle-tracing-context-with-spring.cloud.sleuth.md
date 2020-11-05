## Distributed tracing

![Trace Span System Workflow](https://github.com/wk-tw/prez-tech-201106/blob/master/images/trace-span-system-workflow.png)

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