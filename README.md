# Resume Creator v3

A Streamlit resume/CV generator prototype. The UI accepts a job description, company name and a resume style, then calls the document builder and offers DOCX downloads with keyword-coverage and ATS-lint reports.

## Repository contents

- [streamlit_app.py](streamlit_app.py): user interface.
- [scripts/](scripts/): document-building code.
- [templates/](templates/) and [profile/](profile/): generation inputs.
- [requirements.txt](requirements.txt): recorded dependencies.

## Status and limitations

This is the v3 implementation, distinct from the separately maintained [Resume Creator V6](https://github.com/GrahamArdent/resume-creator-v6). Source inspection on December 27, 2026 establishes the intended UI flow; a clean installation and successful generation have not been verified by this review. In particular, the UI imports a top-level `utils` module that is absent from the root listing, so setup needs reconciliation before a working quick start can be claimed.

Use synthetic profile data for development and review generated claims before using an application package.

[Previous README and historical usage](https://github.com/GrahamArdent/Resume-Creator/blob/2fb855fcbd73137dcb3e8a7f02c4d0ead53ea8b9/README.md) remain available for provenance; historical instructions do not override current owner records.
