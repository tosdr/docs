# ToS;DR Security Policy

* [Reporting a Vulnerability](./#Reporting-a-Vulnerability)
* [Acknowledgements](./#Acknowledgements)

### Reporting a Vulnerability <a href="#tos-drsecuritypolicy-reportingavulnerability" id="tos-drsecuritypolicy-reportingavulnerability"></a>

If you think you've identified a security issue in any ToS;DR Project, please **do not** report the issue publicly via our forums, Discord, code copository, a merge request, or any other public venue.

Instead, report a Security Vulnerability via email to [security@tosdr.org](mailto:security@tosdr.org). Please include as many details as possible, including a minimal reproducible example of the issue, and an idea of how exploitable/severe you think it is.

**Do not** provide a merge request to fix the issue, as there is currently no way to make confidential merge requests on [GitHub](https://github.com).

If you have patches which fix the security issue, please attach them to your security vulnerability report as patch files.

Security vulnerability reports are only visible to the reporter and the ToS;DR Staff.

The next steps are then:

* The report is triaged.
* Code is audited to find any potential similar problems.
* The fix is prepared for the most recent stable branch.
* The fix is submitted to the public repository.
* On the day the issue and fix are made public, an announcement is made on [docs.tosdr.org](https://docs.tosdr.org).
* The fix will be deployed into production.

### Acknowledgements <a href="#tos-drsecuritypolicy-acknowledgements" id="tos-drsecuritypolicy-acknowledgements"></a>

This text was partially based on the\
[github.com/containers security policy](https://github.com/containers/common/blob/master/SECURITY.md),\
[flatpak security policy](https://github.com/flatpak/flatpak/blob/master/SECURITY.md),\
[gnome security policy](https://gitlab.gnome.org/GNOME/glib/-/blob/master/SECURITY.md).
