# Build the report: make  (needs TeX Live with IEEEtran, pgfplots, vntex)
main.pdf: main.tex refs.bib $(wildcard figures/*)
	latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex

figures: figures/network.pdf
figures/%.pdf: figures/src/%.tex
	cd figures/src && pdflatex -interaction=nonstopmode $*.tex && cp $*.pdf ../$*.pdf && rm -f $*.aux $*.log $*.pdf

clean:
	latexmk -c main.tex

.PHONY: clean figures
