![notasTec](https://github.com/ppKrauss/diario-livre-apoio/blob/master/assets/notasTecnicas-CGM-COLAB.png)

As _Notas Técnicas CGM-COLAB_ são uma iniciativa conjunta da [CGM-SP](http://www.prefeitura.sp.gov.br/cidade/secretarias/controladoria_geral) com o o [COLAB-USP](http://colab.each.usp.br/).  A produção dos conteúdos, até a sua revisão final, será mantida "fechada" para o grupo de colaboradores. Quem tiver interesse em ajudar, entrar em contato por com ppkrauss at gmail com.

Por hora estão definidos os seguintes títulos:

* _Nota Técnica CGM-COLAB-01_ - Caracterização e extração das separatas do DOM-SP, Peter e Guilherme.
* _Nota Técnica CGM-COLAB-02_ - Identificadores públicos padronizados das separatas, Peter e Guilherme.
* _Nota Técnica CGM-COLAB-03_ - Requisitos e especificações formais do Diário Livre, Andrés?  Em avaliação se alguém terá tempo de redigir.

----

A seguir os requisitos, pendências ou sumário de conteúdo de cada NT-CGM-COLAB:

## NT01 ##

## NT02 ##

## NT03 ##
1) a case de dados com todos os conteúdos "scrapiados" do Diário Oficial, com auxílio da interpretação dada pelas retrancas.
1.1) como fazer a carga inicial
1.2) como manter no futuro a mesma qualidade se permanecer mesmo esquemão de retrancas
1.3) como fazer uso de melhora futura (ex. usando Diário Oficial XML-LexML ao invez de TXT-Retrancoide) 

2) a ferramenta de busca pelos conteúdos da base de dados.
    na espec ... barrar empresa que não use PostgreSQL, mas não barrar empresa que queira usar ElasticSearch ou direto PgSearch no lugar do solr

Não sei se posso ajudar muito nessa nota técnica então. Seria algo como:
- Fazer em software livre e usar ferramentas software livre (Solr, PostgreSQL
  etc)
- Ter URIs para cada artigo
- Filtragem pelo máximo de metadados
- Deixar baixar base integral
- Deixar se inscrever para receber avisos por e-mail quando alguma palavra
  desejada aparecer nos artigos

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
 