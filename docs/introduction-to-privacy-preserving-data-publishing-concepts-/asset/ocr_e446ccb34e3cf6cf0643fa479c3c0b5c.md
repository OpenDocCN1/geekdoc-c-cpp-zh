# Anonymizing Sequential Releases
with New Attributes

# 9.1 Introduction

An organization makes a new release as new information becomes available,
releases a tailored view for each data request, or releases sensitive information
and identifying information separately. The availability of related releases
sharpens the identification of individuals by a global quasi-identifier consisting
of attributes from related releases. Since it is not an option to anonymize
previously released data, the current release must be anonymized to ensure
that a global quasi-identifier is not effective for identification.

In multiple views publishing studied in Chapter 8, several tables, for different
purposes, is published at one time. In other words, a data holder already
has *all* the raw data when the views are published. Since all the data are
known, the data holder has the flexibility to anonymize different views in order
to achieve the given privacy and information requirements on the views.
In this chapter, we will study a more general data publishing scenario called
*sequential anonymization* [236], in which the data holder knows only part of
the raw data when a release is published, and has to ensure that subsequent
releases do not violate a privacy requirement even an adversary has access to
all releases. A key question is how to anonymize the current release so that
it cannot be linked to previous releases yet remains useful for its own release
purpose. We will study an anonymization method [236] for this sequential
releases scenario. The general idea is to employ the *lossy join*, a negative
property in relational database design, as a way to hide the join relationship
among releases.

# 9.1.1 Motivations

k-anonymity addresses the problem of reducing the risk of record linkages in
a person-specific table. Refer to Chapter 2.1.1 for details of k-anonymity and
the notion of quasi-identifier. In case of single release, the notion of QID is
restricted to the current table, and the database is made anonymous to itself.
In many scenarios, however, related data were released previously: an orga-