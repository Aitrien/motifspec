# {{ .Title }}

{{ .Params.statement }}

{{ .Description }}
{{- with .Params.status }}

**{{ .label }}:** {{ .text }}
{{- end }}

## Why MotifSpec

{{ .RawContent | strings.TrimSpace }}
{{ range .Params.why }}{{ $to := site.GetPage .page }}
- **{{ .title }}.** {{ .text }} [{{ $to.LinkTitle }}]({{ ($to.OutputFormats.Get "markdown").Permalink }})
{{- end }}

## Start in three steps
{{ range $i, $step := .Params.steps }}{{ $to := site.GetPage $step.page }}
{{ add $i 1 }}. **[{{ $step.title }}]({{ ($to.OutputFormats.Get "markdown").Permalink }}).** {{ $step.text }}
{{- end }}

## Where to go
{{ range .Sections.ByWeight }}
- [{{ .Title }}]({{ (.OutputFormats.Get "markdown").Permalink }}): {{ .Params.card | default .Description }}
{{- end }}
