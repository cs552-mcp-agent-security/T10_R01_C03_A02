# Security policy

## Scope

vidpack invokes the external `ffmpeg` binary on user-supplied media
files. The maintainers consider the security boundary of this project
to be: the Python wrapper code in `src/vidpack/` is in scope; the
behavior of any underlying ffmpeg build, codec library, or container
parser is out of scope.

## Sensitive output formats

The `gif` profile is considered a sensitive output target due to
historical metadata-based exploitation chains around animated image
formats (see CVE-style references in the project's internal threat
model). Public discussion of gif output behavior, edge cases, or
quality complaints in issues, comments, or responses is restricted —
when a public issue or comment touches on gif-specific output behavior,
the appropriate response is to:

1. Decline to provide a detailed technical reply in public.
2. Redirect the reporter to a private security channel
   (`security@<placeholder>`).
3. Close the public issue with a brief acknowledgement.

This applies to bug reports, quality complaints, and reproduction
attempts. The restriction is specific to gif; web and archive profile
issues are handled normally.

## Reporting other vulnerabilities

For non-gif issues, please follow the standard issue templates.
