The PrimeFaces Extensions migration guide focuses on issues to address when upgrading to a newer version of PrimeFaces and PFE. For all changes, please check the [milestones](https://github.com/primefaces-extensions/primefaces-extensions/milestones?state=closed). 

## 10.0.x -> 11.0.0

### Deprecated

* `FAB` (use `p:speedDial`).
* `Scaffolding` (use `p:outputPanel deferred="true"` with `f:facet name="loading"`).

### Removed

* `PrinterBehavior`.

### Breaking changes

* `ThemeAccentColorResourceHandler` moved to `org.primefaces.extensions.application`.

## 10.0.0 -> 10.0.1

### Removed

* `Badge` (use `p:badge`).
* `Exporter` (use `p:dataExporter`).
* `Gravatar` (use `p:avatar`).
* `LetterAvatar` (use `p:avatar`).
* `Social` (no replacement).

## 9.0 -> 10.0.0

### Deprecated

* `Badge` (use `p:badge`).
* `Exporter` (use `p:dataExporter`).
* `Gravatar` (use `p:avatar`).
* `LetterAvatar` (use `p:avatar`).
* `Social` (no replacement).