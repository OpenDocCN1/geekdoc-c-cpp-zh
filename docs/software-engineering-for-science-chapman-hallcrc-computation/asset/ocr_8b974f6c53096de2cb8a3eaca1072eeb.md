The problem statement's main impact on software quality is through improving reuse, since a clear statement positions the current work relative to similar software products. If the problem statement shows too much overlap with existing products, the decision may be made to go in another direction. Moreover, the information in the problem statement might be enough to encourage future users and developers to adopt this project, rather than develop something new. The problem statement also improves quality, since it provides focus for subsequent work and documents.

# 2.2.2 Development Plan

The recommendations in this section imply a set of documents (Table 2.2), but the specific contents of these documents and the process that underlies them is not prescribed. As mentioned in Section 2.1, the external documentation follows a “faked” rational process, but the internal process can be anything that the developers desire. The development plan is where this internal process is specified. The specific parts of the plan should include the following:

+   - What documents will be created?
+   - What template, including rules and guidelines, will be followed?
+   - What internal process will be employed?
+   - What technology infrastructure (development support tools) will be used (see Section 2.2.8)?
+   - What are the coding standards?
+   - In the case of open source software, how does one contribute?

GRASS (Geographic Resources Analysis Support System) [72] provides a good example of community developed software that has a clear software development process and development support tool infrastructure [85]. The seismology software Earthworm [77] provides another solid example. The development plan for Earthworm distinguishes between three different categories of software: core, contributed and encapsulated. In addition, details are provided on the expected coding standards and on how to contribute to the project. Unfortunately, the requirements for contributing to Earthworm are sparse and the support tools seem to be limited to issue tracking.

The presence of a development plan immediately improves the qualities of visibility and transparency, since the development process is now defined. The plan also improves reproducibility, since it records the development and testing details. Depending on the choices made, the development support tools, such as version control and issue tracking, can have a direct impact on the quality of maintainability.