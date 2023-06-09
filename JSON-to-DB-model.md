# Notes regarding the SCOAP3 DB Model 






### Fields found in all records (58213)
Fetched from elasticsearch index `scoap3-records-record-1646817334` (from prod environment, 09.06.2023)

Total amount of records: 58213

| Count |             Source Field             | Used  |             Dest Field             |                                                   Note                                                    |
| :---: | :----------------------------------: | :---: | :--------------------------------: | :-------------------------------------------------------------------------------------------------------: |
| 58213 |            control_number            |       |                                    |                                                                                                           |
| 58213 |                 dois                 |   x   | article_identifier.identifier_type |                                                                                                           |
| 58213 |               _updated               |   x   |         article.updated_at         |                                                                                                           |
| 58213 |    publication_info.journal_title    |   x   |   publication_info.journal_title   |                                                                                                           |
| 58213 |               imprints               |       |                                    |                                                                                                           |
| 58213 |               _created               |   x   |         article.created_at         |                                                                                                           |
| 58213 |            imprints.date             |       |                                    |                                                                                                           |
| 58213 |        publication_info.year         |   x   |    publication_info.volume_year    |                                                                                                           |
| 58213 |             license.url              |   x   |            license.url             |                                                                                                           |
| 58213 |       acquisition_source.date        |       |                                    |                                                                                                           |
| 58213 |          acquisition_source          |       |                                    |                                                                                                           |
| 58213 |                 year                 |       |                                    |                                                                                                           |
| 58213 |      acquisition_source.method       |       |                                    |                                                                                                           |
| 58213 |                titles                |   x   |           article.title            |                                                                                                           |
| 58213 |             titles.title             |   x   |           article.title            |                                                                                                           |
| 58213 |      acquisition_source.source       |       |                                    |                                                                                                           |
| 58213 |          imprints.publisher          |   x   |           publisher.name           |                                                                                                           |
| 58213 |              abstracts               |   x   |          article.abstract          |                                                                                                           |
| 58213 |              dois.value              |   x   | article_identifier.identifier_type |                                                                                                           |
| 58213 |           publication_info           |   x   |          publication_info          |                                                                                                           |
| 58213 |               license                |   x   |              license               |                                                                                                           |
| 58213 |         record_creation_date         |       |                                    |                                                                                                           |
|  ---  |                 ---                  |  ---  |                ---                 |                                                    ---                                                    |
| 58207 |               $schema                |       |                                    |                                                                                                           |
| 58206 |               authors                |   x   |               author               |                                                                                                           |
| 58205 |          authors.full_name           |       |                                    |                                                                                                           |
| 58192 |             _oai.updated             |       |                                    |                                                                                                           |
| 58192 |                 _oai                 |       |                                    |                                                                                                           |
| 58192 |               _oai.id                |       |                                    |                                                                                                           |
| 58182 |             _files.size              |       |                                    |                                                                                                           |
| 58182 |              _files.key              |       |                                    |                                                                                                           |
| 58182 |            _files.bucket             |       |                                    |                                                                                                           |
| 58182 |           _files.checksum            |       |                                    |                                                                                                           |
| 58182 |                _files                |       |                                    |                                                                                                           |
| 58182 |           _files.filetype            |       |                                    |                                                                                                           |
| 58182 |          _files.version_id           |       |                                    |                                                                                                           |
| 58143 |     authors.affiliations.country     |   x   |            country.name            |                                                                                                           |
| 58143 |         authors.affiliations         |   x   |            affiliation             |                                                                                                           |
| 58140 |      authors.affiliations.value      |   x   |         affiliation.value          |                                                                                                           |
| 58021 |           abstracts.source           |       |                                    |                                                                                                           |
| 58021 |            titles.source             |       |                                    |                                                                                                           |
| 58021 | acquisition_source.submission_number |       |                                    |                                                                                                           |
| 58011 |      publication_info.material       |       |                                    |                                                                                                           |
| 58010 |           authors.surname            |   x   |          author.last_name          |                                                                                                           |
| 58002 |         authors.given_names          |   x   |         author.first_name          |                                                                                                           |
| 57898 |           license.license            |   x   |            license.name            |                                                                                                           |
| 57780 |           abstracts.value            |   x   |          article.abstract          |                                                                                                           |
| 57309 |              copyright               |   x   |             copyright              |                                                                                                           |
| 44612 |              _oai.sets               |       |                                    |                                                                                                           |
| 42257 |               page_nr                |       |                                    | i thinks thats the amount of pages, maybe we can use it to calc page_end or start if only one is provided |
| 41232 |            copyright.year            |   x   |           copyright.year           |                                                                                                           |
| 41135 |         collections.primary          |       |                                    |           This is mostly the name of the Journal, sometimes also 'HEP', 'Citeable', 'Published'           |
| 41135 |             collections              |       |                                    |                                                                                                           |
| 40118 |   publication_info.journal_volume    |   x   |  publication_info.journal_volume   |                                                                                                           |
| 38190 |    publication_info.journal_issue    |   x   |   publication_info.journal_issue   |                                                                                                           |
| 37728 |         copyright.statement          |   x   |        copyright.statement         |                                                                                                           |
| 37186 |         arxiv_eprints.value          |       |                                    |                                                                                                           |
| 37186 |            arxiv_eprints             |   x   |       article_arxiv_category       |                                                                                                           |
| 37025 |       arxiv_eprints.categories       |   x   | article_arxiv_category.categories  |                                                                                                           |
| 36692 |     publication_info.page_start      |   x   |    publication_info.page_start     |                                                                                                           |
| 31658 |           authors.raw_name           |       |                                    |                                            Not needed i think                                             |
| 25584 |           copyright.holder           |   x   |          copyright.holder          |                                                                                                           |
| 25414 |            authors.email             |   x   |            author.email            |                                                                                                           |
| 23309 |        publication_info.artid        |   x   |       publication_info.artid       |                                                                                                           |
| 23142 |      publication_info.page_end       |   x   |     publication_info.page_end      |                                                                                                           |
| 19252 |  authors.affiliations.organization   |   x   |      affiliation.organization      |                                                                                                           |
| 6374  |            authors.orcid             |   x   |      author.author_identifier      |                                                                                                           |
| 3745  |          copyright.material          |       |                                    |                                                                                                           |
| 2355  |            collaborations            |   x   |     experimental_collaboration     |                                                                                                           |
| 2355  |         collaborations.value         |   x   |  experimental_collaboration.name   |                                                                                                           |
|   7   |            earliest_date             |       |                                    |                                                                                                           |
|   7   |             local_files              |       |                                    |                                                                                                           |
|   7   |          local_files.value           |       |                                    |                                                                                                           |
|   7   |             _collections             |       |                                    |                                                                                                           |
|   7   |      local_files.value.filetype      |       |                                    |                                                                                                           |
|   7   |        local_files.value.path        |       |                                    |                                                                                                           |
|   6   |          authors.given_name          |       |                                    |                                        Typo, should be given_names                                        |
|   3   |           titles.subtitle            |       |                                    |                                                                                                           |
|   1   |       publication_info.$schema       |       |                                    |                                                                                                           |
|   1   |  authors.affiliations.organization:  |       |                                    |                                                                                                           |
|   1   |        authors.collaborations        |       |                                    |                                                                                                           |
|   1   |    authors.affiloiations.country     |       |                                    |                                       Typo, should be affiliations                                        |
|   1   |        authors.affiloiations         |       |                                    |                                       Typo, should be affiliations                                        |
|   1   |     authors.affiloiations.values     |       |                                    |                                       Typo, should be affiliations                                        |





## Fields to fill

### article 

|       Field       |  Key  | Unique | Blank | Nullable |    Source field    |                     Notes                     |
| :---------------: | :---: | :----: | :---: | :------: | :----------------: | :-------------------------------------------: |
|        id         |  PK   |   x    |       |          |                    |                                               |
|  reception_date   |       |        |   x   |    x     |                    |                                               |
|  acceptance_date  |       |        |   x   |    x     |                    |                                               |
| publication_date  |       |        |   x   |    x     |                    |                                               |
| first_online_date |       |        |   x   |    x     |                    |                                               |
|       title       |       |        |       |          |  titles[0].title   |                                               |
|     subtitle      |       |        |   x   |    x     | titles[0].subtitle |             Missing in some cases             |
|     abstract      |       |        |   x   |    x     | abstracts[0].value |             Missing in some cases             |
| related_licenses  |       |        |       |          |         -          |                  License IDs                  |
| related_materials |       |        |   x   |    x     |         -          |             related_material IDs              |
|    created_at     |       |        |       |          |      _created      | May need changed because its auto set usually |
|    updated_at     |       |        |       |          |      _updated      | May need changed because its auto set usually |


### Enum article_identifier_type
* DOI
* ARXIV




### article_identifier
|      Field       |  Key  | Unique | Blank | Nullable |                 Source field                  |          Notes          |
| :--------------: | :---: | :----: | :---: | :------: | :-------------------------------------------: | :---------------------: |
|        id        |  PK   |   x    |       |          |                       -                       |                         |
|    article_id    |  FK   |   x    |       |          |                       -                       |                         |
| identifier_type  |       |   x    |       |          | check what is available (dois, arxiv_eprints) | article_identifier_type |
| identifier_value |       |   x    |       |          |        dois.value, arxiv_eprints.value        |                         |


### country 
| Field |  Key  | Unique | Blank | Nullable |         Source field         |                    Notes                    |
| :---: | :---: | :----: | :---: | :------: | :--------------------------: | :-----------------------------------------: |
| code  |  PK   |   x    |       |          |              -               | Not provided (maybe we can use `pycountry`) |
| name  |       |   x    |       |          | authors.affiliations.country |                                             |


### author 
|    Field     |  Key  | Unique | Blank | Nullable |    Source field     |               Notes               |
| :----------: | :---: | :----: | :---: | :------: | :-----------------: | :-------------------------------: |
|      id      |  PK   |   x    |       |          |          -          |                                   |
|  article_id  |  FK   |        |       |          |          -          |                                   |
|  first_name  |       |        |   x   |    x     | authors.given_names |       Missing in some cases       |
|  last_name   |       |        |   x   |    x     |   authors.surname   |       Missing in some cases       |
|    email     |       |        |   x   |    x     |    authors.email    |       Missing in some cases       |
| author_order |       |        |       |          |          -          | Maybe use order in authors field? |

### Enum author_identifier_type --> keys of authors field
* ORCID


### author_identifier
|      Field       |  Key  | Unique | Blank | Nullable | Source field  |                                     Notes                                      |
| :--------------: | :---: | :----: | :---: | :------: | :-----------: | :----------------------------------------------------------------------------: |
|        id        |  PK   |   x    |       |          |       -       |                                                                                |
|    author_id     |  FK   |   x    |       |          |       -       |                                                                                |
| identifier_type  |       |   x    |       |          |    authors    | author_identifier_type, check what identifier type is present in authors field |
| identifier_value |       |   x    |       |          | authors.orcid |                   take value of the present identifier type                    |


### affiliation
|    Field     |  Key  | Unique | Blank | Nullable |           Source field            |         Notes         |
| :----------: | :---: | :----: | :---: | :------: | :-------------------------------: | :-------------------: |
|      id      |  PK   |   x    |       |          |                 -                 |                       |
|  author_id   |  FK   |        |       |          |                 -                 |                       |
|  country_id  |  FK   |        |       |          |                 -                 |                       |
|    value     |       |        |       |          |    authors.affiliations.value     |                       |
| organization |       |        |   x   |    x     | authors.affiliations.organization | Missing in some cases |


### Enum institution_identifier_type
* ROR


### institution_identifier 
|      Field       |  Key  | Unique | Blank | Nullable | Source field |            Notes            |
| :--------------: | :---: | :----: | :---: | :------: | :----------: | :-------------------------: |
|        id        |  PK   |   x    |       |          |      -       |                             |
|  affiliation_id  |  FK   |   x    |       |          |      -       |                             |
| identifier_type  |       |   x    |       |          |              | institution_identifier_type |
| identifier_value |       |   x    |       |          |              |                             |


### publisher
| Field |  Key  | Unique | Blank | Nullable |    Source field    | Notes |
| :---: | :---: | :----: | :---: | :------: | :----------------: | :---: |
|  id   |  PK   |   x    |       |          |         -          |       |
| name  |       |        |       |          | imprints.publisher |       |


### publication_info
|       Field        |  Key  | Unique | Blank | Nullable |          Source field           |         Notes         |
| :----------------: | :---: | :----: | :---: | :------: | :-----------------------------: | :-------------------: |
|         id         |  PK   |   x    |       |          |                -                |                       |
|     article_id     |  FK   |        |       |          |                -                |                       |
|   journal_volume   |       |        |   x   |    x     | publication_info.journal_volume | Missing in some cases |
|   journal_title    |       |        |       |          | publication_info.journal_title  |                       |
|   journal_issue    |       |        |   x   |    x     | publication_info.journal_issue  | Missing in some cases |
|     page_start     |       |        |   x   |    x     |   publication_info.page_start   | Missing in some cases |
|      page_end      |       |        |   x   |    x     |    publication_info.page_end    | Missing in some cases |
|       artid        |       |        |   x   |    x     |     publication_info.artid      | Missing in some cases |
|    volume_year     |       |        |       |          |      publication_info.year      |                       |
| journal_issue_date |       |        |       |          |                                 |                       |
|    publisher_id    |  FK   |        |       |          |                -                |                       |


### license
| Field |  Key  | Unique | Blank | Nullable |  Source field   |         Notes         |
| :---: | :---: | :----: | :---: | :------: | :-------------: | :-------------------: |
|  id   |  PK   |   x    |       |          |        -        |                       |
|  url  |       |        |       |          |   license.url   |                       |
| name  |       |        |   x   |    x      | license.license | Missing in some cases |

### copyright 
|   Field    |  Key  | Unique | Blank | Nullable |    Source field     |         Notes         |
| :--------: | :---: | :----: | :---: | :------: | :-----------------: | :-------------------: |
|     id     |  PK   |   x    |       |          |          -          |                       |
| article_id |  FK   |        |       |          |          -          |                       |
| statement  |       |        |   x   |    x     | copyright.statement | Missing in some cases |
|   holder   |       |        |   x   |    x     |  copyright.holder   | Missing in some cases |
|    year    |       |        |   x   |    x     |   copyright.year    | Missing in some cases |

### Enum arxiv_category_type --> arxiv_eprints.categories
* "qua.223"

### article_arxiv_category
|   Field    |  Key  | Unique | Blank | Nullable |        Source field         |           Notes           |
| :--------: | :---: | :----: | :---: | :------: | :-------------------------: | :-----------------------: |
|     id     |  PK   |   x    |       |          |              -              |                           |
| article_id |  FK   |        |       |          |              -              |                           |
|  category  |       |        |       |          |  arxiv_eprints.categories   |    arxiv_category_type    |
|  primary   |       |        |       |          | arxiv_eprints.categories[0] | the first one of the list |


### experimental_collaboration
|              Field               |  Key  | Unique | Blank | Nullable |     Source field     |                  Notes                   |
| :------------------------------: | :---: | :----: | :---: | :------: | :------------------: | :--------------------------------------: |
|                id                |  PK   |   x    |       |          |          -           |                                          |
|            article_id            |  FK   |        |       |          |          -           |                                          |
|               name               |       |        |   x   |     x     | collaborations.value |          Missing in some cases           |
| experimental_collaboration_order |       |        |       |          |          -           | Maybe use order in collaborations field? |


### funder
|       Field       |  Key  | Unique | Blank | Nullable | Source field | Notes |
| :---------------: | :---: | :----: | :---: | :------: | :----------: | :---: |
|        id         |  PK   |   x    |       |          |      -       |       |
|    article_id     |  FK   |        |       |          |      -       |       |
| funder_identifier |       |        |       |          |              |       |
|    funder_name    |       |        |       |          |              |       |
|   award_number    |       |        |       |          |              |       |


### Enum related_material_type
* "dataset"
* "software"

### related_material
| Field |  Key  | Unique | Blank | Nullable | Source field |         Notes         |
| :---: | :---: | :----: | :---: | :------: | :----------: | :-------------------: |
|  id   |  PK   |   x    |       |          |      -       |                       |
| title |       |        |       |          |              |                       |
|  doi  |       |        |       |          |              |                       |
| type  |       |        |       |          |              | related_material_type |

