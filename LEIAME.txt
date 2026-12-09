TCC IR Parking - projeto LaTeX (abntex2)

Estrutura:
  main.tex          documento principal
  referencias.bib   referências (estilo abntex2-alf)
  figuras/          figuras 1 a 47 (fig01 ... fig47; as Figuras 21, 22 e 23 têm duas imagens: a e b) e logo do IFCE

Como compilar:
  - Overleaf: envie o .zip, deixe o compilador em pdfLaTeX e compile (já traz abntex2 e babel português).
  - Local: latexmk -pdf main.tex  (precisa de abntex2 e do pacote de idioma português do babel).
