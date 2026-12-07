.PHONY: all clean slides

all: slides

slides: stash.tex preamble.tex
	latexmk -pdf -file-line-error -interaction=nonstopmode -synctex=1 stash.tex

clean:
	latexmk -C stash.tex || true
	rm -f *.aux *.bbl *.blg *.lof *.log *.lot *.nav *.out *.snm *.synctex.gz *.toc *.vrb
