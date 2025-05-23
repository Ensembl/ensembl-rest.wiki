# Ensembl REST APIs

![Ensembl REST API Logo](https://github.com/Ensembl/ensembl-rest/wiki/images/restlogo.png)

Ensembl REST API provides language agnostic bindings to Ensembl data.

- Access it from http://rest.ensembl.org
- Access our GRCh37 site from http://grch37.rest.ensembl.org ([click here for more info](GRCh37-REST-server))

## Ensembl REST 15.11 User Guide

The following guide refers to the 15.11 release of the Ensembl REST API. For support please contact [helpdesk or our dev mailing list](http://www.ensembl.org/info/about/contact).

### Contents

1. [Getting Started](Getting-Started)
2. [Writing Your First Client](Writing-Your-First-Client)
3. Example Clients (all query for a Gene and look for overlapping variation)
  - [Example Java Client](Example-Java-Client)
  - [Example Perl Client](Example-Perl-Client)
  - [Example Python Client](Example-Python-Client)
  - [Example Ruby Client](Example-Ruby-Client)
4. [URL Structure](URL-Structure)
5. [Parameters](Parameters)
6. [API Versioning](API-Versioning)
7. [Output formats](Output-formats)
8. [HTTP Response Codes](HTTP-Response-Codes)
9. [HTTP Headers](HTTP-Headers)
10. [Rate Limits](Rate-Limits)
11. [Cross Origin Resource Sharing and JSON-P](CORS-And-JSONP)
12. [POST Requests (VEP & Archive)](POST-Requests)
13. Version Migration
  - [1.0 to 2.0](1.0-To-2.0-Migration)
  - [1.0 to 3.0](1.0-To-3.0-Migration) (Beta to Gamma)
14. [REST Installation and Development](REST-Installation-and-Development)

### Licensing

The Ensembl REST API & associated Ensembl Perl APIs are available under an Apache 2 license. Please consult the [LICENSE](https://raw.githubusercontent.com/Ensembl/ensembl-rest/master/LICENSE) file for more information. Your usage of the data returned by the service is subject to same conditions as laid out on the [Ensembl website](http://www.ensembl.org/info/about/legal/index.html).

### Citing

If you use the Ensembl REST API please cite Yates et. al. ([doi:10.1093/bioinformatics/btu613](http://europepmc.org/search/?query=DOI:10.1093/bioinformatics/btu613)).

To cite Ensembl data usage, please use Zerbino et. al. ([doi.org/10.1093/nar/gkx1098](https://doi.org/10.1093/nar/gkx1098)).

If you use the VEP in your work, please cite McLaren et. al. ([doi:10.1186/s13059-016-0974-4](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0974-4)).

### Example Clients

All example clients attempt to find variants overlapping the human Gene BRAF. They also attempt to rate limit themselves to 15 requests per second but also look for the `Retry-After` header to ensure they are not rate limited due to shared IP addresses.

- [Perl](Example-Perl-Client)
- [Python](Example-Python-Client)
- [Java](Example-Java-Client)
- [Ruby](Example-Ruby-Client)
- [Java with Unirest](Example-Java-Client-with-Unirest)
