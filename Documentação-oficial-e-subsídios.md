![notasTec](https://github.com/ppKrauss/diario-livre-apoio/blob/master/assets/notasTecnicas-CGM-COLAB.png)

As _Notas Técnicas CGM-COLAB_ são uma iniciativa conjunta da [CGM-SP](http://www.prefeitura.sp.gov.br/cidade/secretarias/controladoria_geral) com o o [COLAB-USP](http://colab.each.usp.br/).  A produção dos conteúdos, até a sua revisão final, será mantida "fechada" para o grupo de colaboradores. Quem tiver interesse em ajudar, entrar em contato por com ppkrauss at gmail com.

Por hora estão definidos os seguintes títulos:

* [_Nota Técnica CGM-COLAB-01_](https://docs.google.com/document/d/1kU4uW2kf_0O1ABZJMdsk_A5vZrpQzD4_FUvJYSPc05Y/) - **Caracterização e extração das separatas do DOM-SP**, Peter e Guilherme.
* [_Nota Técnica CGM-COLAB-02_](https://docs.google.com/document/d/1qCepduLR9QpuZZwrwj2Xmengd-H-62HyOzr9l3rRfa0/) - **Identificadores públicos padronizados das separatas do DOM-SP**, Peter e Guilherme.
* _Nota Técnica CGM-COLAB-03_ - **Requisitos e especificações formais do Diário Livre**, Andrés?  Em avaliação se alguém terá tempo de redigir.

* [_Nota Técnica CGM-COLAB-04_](https://github.com/ppKrauss/diario-livre-apoio/wiki/Documenta%C3%A7%C3%A3o-oficial-e-subs%C3%ADdios) - **Esboço da Arquitetura do back-end do Portal da Transparência**, coletivo dos participantes da Audiência Pública de 13 de maio.

----

A seguir os requisitos, pendências ou sumário de conteúdo de cada NT:

## NT01 ##
... as separatas são partes do DOM-SP que podem ser tratadas e analisadas como conteúdos autốnomos, tais como ''artigos'' de uma revista no padrão [JATS](http://jats.nlm.nih.gov/publishing/tag-library/1.1/element/article.html), mais especificamente os modelos de conteúdo [Indecs](https://en.wikipedia.org/wiki/Indecs_Content_Model) e FRBR ([Functional Requirements for Bibliographic Records](https://en.wikipedia.org/wiki/Functional_Requirements_for_Bibliographic_Records)).

... Na antiga tradição editorial a noção de *reprodução fiel do conteúdo* era aquela "na qual se mantém a mesma composição tipográfica" (Houaiss). Na era digital, o "conteúdo original" não precisa preservar o *layout* ou diagramação originais, mas apenas preservar o conteúdo do original ou "ser obtido da mesma origem". No caso das separatas do Diário Livre, além da ênfase no conceito digital, é importante destacar a relação com o "original": 

* Separatas extraídas do PDF original: por [métodos de ''data scraping''](https://en.wikipedia.org/wiki/Data_scraping) obtém-se o conteúdo original. É como que uma reengenharia do conteúdo (tipicamente obtida por técnicas de conversão de formato ou de [reconstrução por OCR](https://en.wikipedia.org/wiki/Optical_character_recognition)).

* Separatas do Diário Livre: as separatas são obtidas diretamente do *TXT-retranca*, que deu origem à diagramação do PDF. A fonte do conteúdo é a mesma.

## NT02 ##
Estrutura de texto proposta inicialmente.

* Conceitos e problema: introdução, 
  * Desafios na extração de metadados: problema do conjunto incompleto de metadados.
  * Ampliando universo de uso das URNs LEX nos municípios: problema da ausência de maior detalhamento das especificações LexML, que estariam sendo complementadas com a presente NT.
  * Métodos e convenções complementares: a identificação de contratos, licitações e concursos é uma coisa nova para o LexML, as estão sendo fixadas (através da Nota Técnica) convenções que regulamentam esse uso.

* Especificações formais:  a URN LEX é uma sintaxe rígida, e como tal requer uma [especificação formal de sintaxe regular](https://en.wikipedia.org/wiki/Regular_expression) 
  * Sintaxe das URN-LEX das separatas do DOM-SP
  * PURL do Diário Livre: o endereço (URL) da resolução das URNs precisa ter garantias de persistência, para que se possa utiliza-lo em citações duradouras (ex. link em texto gravado no CD-ROM ou papel).   
  * URNs simplificadas e compactas: demanda por resolução de sinônimos oficiais (ex. datas das leis e decretos dispensam dia e mês, requerem apenas ano) e identificadores opacos compactos (uso das URNs em QR-code e outras aplicações).

## NT03 ##
1) a case de dados com todos os conteúdos "scrapiados" do Diário Oficial, com auxílio da interpretação dada pelas retrancas.
1.1) como fazer a carga inicial
1.2) como manter no futuro a mesma qualidade se permanecer mesmo esquemão de retrancas
1.3) como fazer uso de melhora futura (ex. usando Diário Oficial XML-LexML ao invez de TXT-Retrancoide) 

2) a ferramenta de busca pelos conteúdos da base de dados.
    na espec ... barrar empresa que não use PostgreSQL, mas não barrar empresa que queira usar ElasticSearch ou direto PgSearch no lugar do solr

* Requisitos de construção:
  * licenças livres usando ferramentas de software livre, com curadoria e teste do framework (Solr, PostgreSQL, etc.) 

* Arquitetura: baseada em microserviços de busca  resolução de nomes (URNs, nomes e IDs).
  * URN-resolver, cada separata com a sua identificação universal e transparente

* Funcionalidades:
  * Filtragem pelo máximo de metadados
  * Deixar baixar base integral
  * Deixar se inscrever para RSS e receber avisos por e-mail quando alguma palavra desejada aparecer nas separatas.

Isso, antigamente chamavam esse seu texto de "functional specification",
  https://en.wikipedia.org/wiki/Functional_specification
que é de fato o tipo de texto técnico que melhor se aproxima do texto jurídico (Termo de Referência é um documento técnico-juridico) 

Dei uma olhada na minha dissertação, acho que talvez o que tenha faltado de
relevante é:

- Publicação dos artigos em formato HTML (não PDF)
- Acesso via API (para que outros aplicativos consigam fazer buscas
  automáticas no DO)
- Atualização diária dos dados (meio óbvio)

**Reuso de softwares abertos existentes:**
* PostgreSQL: principal mecanismo de SQL tem capacidade para absorver sem maiores modificações as implementações Oracle e MySQL ([migração simples](https://wiki.postgresql.org/wiki/Oracle_to_Postgres_Conversion)) 
* Diário Livre do COLAB-USP: não requer maiores adaptações, contempla 90% das especificações,
** ... git
* LexML: a ferramenta de busca contempla uma parte das especificações de busca, apresentação das separatas e resolução de identificadores. A busca, deve-se realçar, é realizada apenas pelos metadados, o engine do LexML não contempla atualmente a busca por inteiro teor.
** .. git

## Outras referências e links

* _Portal de Busca LexML_, http://www.lexml.gov.br/

* Especificação da _URN LEX Brasil_, http://projeto.lexml.gov.br/documentacao/Parte-2-LexML-URN.pdf

* LexML Brasil, https://pt.wikipedia.org/wiki/LexML_Brasil

* Etc.

   * [Diretrizes tecnológicas para o portal de transparência do município de São Paulo](https://docs.google.com/document/d/1EYWfgk-BqCoXD4OFpLSD9aOMe2bog7EtBLnfsx0VuJ4/) - GDoc de autoria do COLAB.

   * [CONSULTA PÚBLICA: NOVO PORTAL DA TRANSPARÊNCIA](http://saopauloaberta.prefeitura.sp.gov.br/index.php/minuta/consulta-publica-novo-portal-da-transparencia/)
 