As described in Section 9.4, an analysis of a system’s attack surface during design should help reduce system exposure. The attack surface is an inherent property of a system, independent of any vulnerabilities, known or undiscovered. It is also independent of an attacker’s capabilities and behavior. The size of the attack surface is one measure of a system’s security. Periodically measuring the attack surface allows developers to determine if the attack surface is growing or shrinking and, in the latter case, evaluate if this attack growth is necessary.

Pratyusa Manadhata and Jeannette Wing [Manadhata 2010] developed a formal model for a system’s attack surface and used it to compare versions of enterprise-level software systems. The same researchers demonstrated that a majority of patches in open source software, for example, Firefox and ProFTP server, reduce the system’s attack surface measurement.

Microsoft has developed and made available a free Attack Surface Analyzer tool that catalogs changes made to the operating system attack surface by the installation of new software on Microsoft-based systems [LaRue 2012]. The tool allows

+   - Developers to view changes in the attack surface resulting from the introduction of their code onto the Windows platform
+   - IT professionals to assess the aggregate attack surface change by the installation of an organization’s line of business applications
+   - IT security auditors to evaluate the risk of a particular piece of software installed on the Windows platform during threat risk reviews
+   - IT security incident responders to gain a better understanding of the state of a system’s security during investigations (if a baseline scan was taken of the system during the deployment phase)

This ability to analyze and compare consequences to a system’s attack surface is a requirement of Microsoft’s SDL verification phase.

# 9.7. Summary

A number of existing practices, processes, tools, and techniques can be used to improve the quality and security of developed software. Evidence of the effectiveness of these mitigation strategies is primarily anecdotal, although many may well be effective in preventing or eliminating vulnerabilities from code. Steve Lipner and Michael Howard present empirical evidence that suggests that the activities of the SDL (such as threat modeling) have reduced security bulletins for conforming development efforts [Lipner 2005].

Secure coding requires an accurate understanding of the problem and a uniform application of effective solutions. Secure system development requires that secure coding practices be ubiquitously applied throughout the software development life cycle.

A strong correlation exists between normal code defects and vulnerabilities [Alhazmi 2005b]. As a result, decreasing software defects can also be effective in eliminating vulnerabilities (although it is always more efficient to directly target security flaws).

# 9.8. Further Reading

The CERT C Secure Coding Standard [Seacord 2008] continues where this book ends by defining a set of rules and recommendations for secure coding in C. The CERT C Secure Coding Standard is organized as a reference and includes additional details that could not be included in this book because of size constraints.

For more on input validation, read the “Input Validation” chapter from John Viega and Matt Messier’s *Secure Programming Cookbook for C and C++* [Viega 2003] and also the “Validate All Input” chapter from David Wheeler’s book *Secure Programming for Linux and UNIX HOWTO* [Wheeler 2003].