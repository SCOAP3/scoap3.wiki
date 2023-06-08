# Notes regarding the SCOAP3 DB Model 



### Fields found in ~600 sample records 

Total amount of records: 583

| Count |                 Source Field                  | Used  |            Dest Field             |                                                   Note                                                    |
| :---: | :-------------------------------------------: | :---: | :-------------------------------: | :-------------------------------------------------------------------------------------------------------: |
|  583  |                   metadata                    |   x   |                 -                 |                                                                                                           |
|  583  |      metadata.acquisition_source.source       |       |                                   |                                                                                                           |
|  583  |           metadata.publication_info           |   x   |         publication_info          |                                                                                                           |
|  583  |             metadata.titles.title             |   x   |           article.title           |                                                                                                           |
|  583  |              metadata.dois.value              |       |                                   |                           We only have a field for the doi in related materials                           |
|  583  |    metadata.publication_info.journal_title    |   x   |  publication_info.journal_title   |                                                                                                           |
|  583  |             metadata.license.url              |   x   |            license.url            |                                                                                                           |
|  583  |               metadata._oai.id                |       |                                   |                                                                                                           |
|  583  |         metadata.record_creation_date         |       |                                   |                                                                                                           |
|  583  |          metadata.imprints.publisher          |   x   |          publisher.name           |                                                                                                           |
|  583  |                  links.self                   |       |                                   |                                                                                                           |
|  583  |                 metadata._oai                 |       |                                   |                                               What is this?                                               |
|  583  |            metadata.imprints.date             |       |                                   |                                                                                                           |
|  583  |       metadata.acquisition_source.date        |       |                                   |                                                                                                           |
|  583  |                 metadata.dois                 |       |                                   |                                                                                                           |
|  583  |                     links                     |       |                                   |                                                                                                           |
|  583  |                    updated                    |   x   |        article.updated_at         |                                                                                                           |
|  583  |               metadata.imprints               |       |                                   |                                                                                                           |
|  583  |          metadata.authors.full_name           |       |                                   |                                             Not need i think                                              |
|  583  |          metadata.acquisition_source          |       |                                   |                                     Has this to do with the funding?                                      |
|  583  |            metadata.control_number            |       |                                   |                                                                                                           |
|  583  |               metadata.authors                |   x   |              author               |                                                                                                           |
|  583  |     metadata.authors.affiliations.country     |   x   |           country.name            |                                                                                                           |
|  583  |               metadata.$schema                |       |                                   |                                                                                                           |
|  583  |      metadata.authors.affiliations.value      |   x   |         affiliation.value         |                                                                                                           |
|  583  |        metadata.publication_info.year         |   x   |   publication_info.volume_year    |                                                                                                           |
|  583  |                    created                    |   x   |        article.created_at         |                                                                                                           |
|  583  |              metadata.abstracts               |   x   |                 -                 |                                                                                                           |
|  583  |         metadata.authors.affiliations         |   x   |            affiliation            |                                                                                                           |
|  583  |               metadata.license                |   x   |              license              |                                                                                                           |
|  583  |                      id                       |       |                                   |                                    Do we want to use the current ids?                                     |
|  583  |                metadata.titles                |   x   |           article.title           |                                                                                                           |
|  583  |             metadata._oai.updated             |       |                                   |                                                                                                           |
|  583  |      metadata.acquisition_source.method       |       |                                   |                                                                                                           |
|  582  |           metadata._files.checksum            |       |                                   |                                                                                                           |
|  582  |          metadata._files.version_id           |       |                                   |                                                                                                           |
|  582  |                metadata._files                |       |                                   |                                             What is this for?                                             |
|  582  |            metadata._files.bucket             |       |                                   |                                                                                                           |
|  582  |              metadata._files.key              |       |                                   |                                                                                                           |
|  582  |           metadata._files.filetype            |       |                                   |                                                                                                           |
|  582  |             metadata._files.size              |       |                                   |                                                                                                           |
|  581  |      metadata.publication_info.material       |       |                                   |                                                                                                           |
|  580  |         metadata.authors.given_names          |   x   |         author.first_name         |                                                                                                           |
|  580  |           metadata.authors.surname            |   x   |         author.last_name          |                                                                                                           |
|  580  |           metadata.abstracts.source           |       |                                   |                                                                                                           |
|  580  | metadata.acquisition_source.submission_number |       |                                   |                                                                                                           |
|  580  |            metadata.titles.source             |       |                                   |                                                                                                           |
|  578  |           metadata.license.license            |   x   |           license.name            |                                                                                                           |
|  577  |           metadata.abstracts.value            |   x   |         article.abstract          |                                                                                                           |
|  575  |              metadata.copyright               |   x   |             copyright             |                                                                                                           |
|  463  |              metadata._oai.sets               |       |                                   |                                                                                                           |
|  430  |            metadata.copyright.year            |   x   |          copyright.year           |                                                                                                           |
|  427  |         metadata.collections.primary          |       |                                   |           This is mostly the name of the Journal, sometimes also 'HEP', 'Citeable', 'Published'           |
|  427  |             metadata.collections              |       |                                   |                                                                                                           |
|  420  |   metadata.publication_info.journal_volume    |   x   |  publication_info.journal_volume  |                                                                                                           |
|  411  |               metadata.page_nr                |       |                                   | i thinks thats the amount of pages, maybe we can use it to calc page_end or start if only one is provided |
|  387  |    metadata.publication_info.journal_issue    |   x   |  publication_info.journal_issue   |                                                                                                           |
|  367  |         metadata.copyright.statement          |   x   |        copyright.statement        |                                                                                                           |
|  360  |         metadata.arxiv_eprints.value          |       |                                   |                                             idk what this is                                              |
|  360  |            metadata.arxiv_eprints             |   x   |      article_arxiv_category       |                                                                                                           |
|  360  |       metadata.arxiv_eprints.categories       |   x   | article_arxiv_category.categories |                                                                                                           |
|  359  |     metadata.publication_info.page_start      |   x   |    publication_info.page_start    |                                                                                                           |
|  292  |           metadata.authors.raw_name           |       |                                   |                                            Not needed i think                                             |
|  277  |           metadata.copyright.holder           |   x   |         copyright.holder          |                                                                                                           |
|  275  |            metadata.authors.email             |   x   |           author.email            |                                                                                                           |
|  252  |        metadata.publication_info.artid        |   x   |      publication_info.artid       |                                                                                                           |
|  242  |      metadata.publication_info.page_end       |   x   |     publication_info.page_end     |                                                                                                           |
|  204  |  metadata.authors.affiliations.organization   |   x   |     affiliation.organization      |                                                                                                           |
|  68   |            metadata.authors.orcid             |   x   |     author.author_identifier      |                                                                                                           |
|  42   |          metadata.copyright.material          |       |                                   |                                                                                                           |
|  18   |            metadata.collaborations            |   x   |    experimental_collaboration     |                                                                                                           |
|  18   |         metadata.collaborations.value         |   x   |  experimental_collaboration.name  |                                                                                                           |





## Fields to fill

### article 

|       Field       |  Key  | Unique | Blank | Nullable |        Source field         |                     Notes                     |
| :---------------: | :---: | :----: | :---: | :------: | :-------------------------: | :-------------------------------------------: |
|        id         |  PK   |   x    |       |          |                             |                                               |
|  reception_date   |       |        |       |          |                             |                                               |
|  acceptance_date  |       |        |       |          |                             |                                               |
| publication_date  |       |        |       |          |                             |                                               |
| first_online_date |       |        |       |          |                             |                                               |
|       title       |       |        |       |          |  metadata.titles[0].title   |                                               |
|     subtitle      |       |        |       |          |              -              |                 Not provided                  |
|     abstract      |       |        |   x   |          | metadata.abstracts[0].value |             Missing in some cases             |
| related_licenses  |       |        |       |          |              -              |                  License IDs                  |
| related_materials |       |        |       |          |              -              |             related_material IDs              |
|    created_at     |       |        |       |          |           created           | May need changed because its auto set usually |
|    updated_at     |       |        |       |          |           updated           | May need changed because its auto set usually |


### Enum article_identifier_type
* ORCID




### article_identifier
|      Field       |  Key  | Unique | Blank | Nullable | Source field |          Notes          |
| :--------------: | :---: | :----: | :---: | :------: | :----------: | :---------------------: |
|        id        |  PK   |   x    |       |          |      -       |                         |
|    article_id    |  FK   |   x    |       |          |      -       |                         |
| identifier_type  |       |   x    |       |          |              | article_identifier_type |
| identifier_value |       |   x    |       |          |              |                         |


### country 
| Field |  Key  | Unique | Blank | Nullable |             Source field              |                    Notes                    |
| :---: | :---: | :----: | :---: | :------: | :-----------------------------------: | :-----------------------------------------: |
| code  |  PK   |   x    |       |          |                   -                   | Not provided (maybe we can use `pycountry`) |
| name  |       |   x    |       |          | metadata.authors.affiliations.country |                                             |


### author 
|    Field     |  Key  | Unique | Blank | Nullable |         Source field         |               Notes               |
| :----------: | :---: | :----: | :---: | :------: | :--------------------------: | :-------------------------------: |
|      id      |  PK   |   x    |       |          |              -               |                                   |
|  article_id  |  FK   |        |       |          |              -               |                                   |
|  first_name  |       |        |   x   |          | metadata.authors.given_names |       Missing in some cases       |
|  last_name   |       |        |   x   |          |   metadata.authors.surname   |       Missing in some cases       |
|    email     |       |        |   x   |          |    metadata.authors.email    |       Missing in some cases       |
| author_order |       |        |       |          |              -               | Maybe use order in authors field? |

### Enum author_identifier_type --> keys of authors field
* ORCID


### author_identifier
|      Field       |  Key  | Unique | Blank | Nullable |      Source field      |                                     Notes                                      |
| :--------------: | :---: | :----: | :---: | :------: | :--------------------: | :----------------------------------------------------------------------------: |
|        id        |  PK   |   x    |       |          |           -            |                                                                                |
|    author_id     |  FK   |   x    |       |          |           -            |                                                                                |
| identifier_type  |       |   x    |       |          |    metadata.authors    | author_identifier_type, check what identifier type is present in authors field |
| identifier_value |       |   x    |       |          | metadata.authors.orcid |                   take value of the present identifier type                    |


### affiliation
|    Field     |  Key  | Unique | Blank | Nullable |                Source field                |         Notes         |
| :----------: | :---: | :----: | :---: | :------: | :----------------------------------------: | :-------------------: |
|      id      |  PK   |   x    |       |          |                     -                      |                       |
|  author_id   |  FK   |        |       |          |                     -                      |                       |
|  country_id  |  FK   |        |       |          |                     -                      |                       |
|    value     |       |        |       |          |    metadata.authors.affiliations.value     |                       |
| organization |       |        |   x   |          | metadata.authors.affiliations.organization | Missing in some cases |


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
| Field |  Key  | Unique | Blank | Nullable |        Source field         | Notes |
| :---: | :---: | :----: | :---: | :------: | :-------------------------: | :---: |
|  id   |  PK   |   x    |       |          |              -              |       |
| name  |       |        |       |          | metadata.imprints.publisher |       |


### publication_info
|       Field        |  Key  | Unique | Blank | Nullable |               Source field               |         Notes         |
| :----------------: | :---: | :----: | :---: | :------: | :--------------------------------------: | :-------------------: |
|         id         |  PK   |   x    |       |          |                    -                     |                       |
|     article_id     |  FK   |        |       |          |                    -                     |                       |
|   journal_volume   |       |        |   x   |    x     | metadata.publication_info.journal_volume | Missing in some cases |
|   journal_title    |       |        |       |          | metadata.publication_info.journal_title  |                       |
|   journal_issue    |       |        |   x   |    x     | metadata.publication_info.journal_issue  | Missing in some cases |
|     page_start     |       |        |   x   |    x     |   metadata.publication_info.page_start   | Missing in some cases |
|      page_end      |       |        |   x   |    x     |    metadata.publication_info.page_end    | Missing in some cases |
|       artid        |       |        |   x   |    x     |     metadata.publication_info.artid      | Missing in some cases |
|    volume_year     |       |        |       |          |      metadata.publication_info.year      |                       |
| journal_issue_date |       |        |       |          |                                          |                       |
|    publisher_id    |  FK   |        |       |          |                    -                     |                       |


### license
| Field |  Key  | Unique | Blank | Nullable |       Source field       |         Notes         |
| :---: | :---: | :----: | :---: | :------: | :----------------------: | :-------------------: |
|  id   |  PK   |   x    |       |          |            -             |                       |
|  url  |       |        |       |          |   metadata.license.url   |                       |
| name  |       |        |   x   |          | metadata.license.license | Missing in some cases |

### copyright 
|   Field    |  Key  | Unique | Blank | Nullable |         Source field         |         Notes         |
| :--------: | :---: | :----: | :---: | :------: | :--------------------------: | :-------------------: |
|     id     |  PK   |   x    |       |          |              -               |                       |
| article_id |  FK   |        |       |          |              -               |                       |
| statement  |       |        |   x   |          | metadata.copyright.statement | Missing in some cases |
|   holder   |       |        |   x   |          |  metadata.copyright.holder   | Missing in some cases |
|    year    |       |        |   x   |    x     |   metadata.copyright.year    | Missing in some cases |

### Enum arxiv_category_type --> metadata.arxiv_eprints.categories
* "qua.223"

### article_arxiv_category
|   Field    |  Key  | Unique | Blank | Nullable |           Source field            |        Notes        |
| :--------: | :---: | :----: | :---: | :------: | :-------------------------------: | :-----------------: |
|     id     |  PK   |   x    |       |          |                 -                 |                     |
| article_id |  FK   |        |       |          |                 -                 |                     |
|  category  |       |        |       |          | metadata.arxiv_eprints.categories | arxiv_category_type |
|  primary   |       |        |       |          |                                   |                     |


### experimental_collaboration
|              Field               |  Key  | Unique | Blank | Nullable |         Source field          |                  Notes                   |
| :------------------------------: | :---: | :----: | :---: | :------: | :---------------------------: | :--------------------------------------: |
|                id                |  PK   |   x    |       |          |               -               |                                          |
|            article_id            |  FK   |        |       |          |               -               |                                          |
|               name               |       |        |   x   |          | metadata.collaborations.value |          Missing in some cases           |
| experimental_collaboration_order |       |        |       |          |               -               | Maybe use order in collaborations field? |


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