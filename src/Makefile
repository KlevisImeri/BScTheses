DOCUMENT=thesis
#MODE=-file-line-error -interaction=nonstopmode --cnf-line 

convert_mermaid:
	@echo "Checking Mermaid diagrams for updates..."
	@if [ -d "./figures" ]; then \
		cd ./figures && \
		for file in *.mmd; do \
			if [ -f "$$file" ]; then \
				pdf_file="$${file%.mmd}.pdf"; \
				if [ ! -f "$$pdf_file" ] || [ "$$file" -nt "$$pdf_file" ]; then \
					echo "Converting $$file to PDF..."; \
					mmdc -t "neutral" -i "$$file" -o "$$pdf_file" -f; \
				else \
					echo "$$pdf_file is up to date."; \
				fi; \
			fi; \
		done; \
	else \
		echo "No figures directory found."; \
	fi

convert_dot:
	@echo "Checking DOT diagrams for updates..."
	@if [ -d "./figures" ]; then \
		cd ./figures && \
		for file in *.dot; do \
			if [ -f "$$file" ]; then \
				pdf_file="$${file%.dot}.pdf"; \
				if [ ! -f "$$pdf_file" ] || [ "$$file" -nt "$$pdf_file" ]; then \
					echo "Converting $$file to $$pdf_file..."; \
					dot -Tpdf "$$file" -o "$$pdf_file"; \
				else \
					echo "$$pdf_file is up to date."; \
				fi; \
			fi; \
		done; \
	else \
		echo "No figures directory found."; \
	fi

all: clean xelatex
	echo

xelatex: compile_xelatex
	mv $(DOCUMENT)-xelatex.pdf ../pdf/$(DOCUMENT).pdf

compile_xelatex: convert_mermaid convert_dot
	xelatex $(MODE) $(DOCUMENT)
	bibtex $(DOCUMENT)
	xelatex $(MODE) $(DOCUMENT)
	xelatex $(MODE) $(DOCUMENT)
	mv $(DOCUMENT).pdf $(DOCUMENT)-xelatex.pdf

pdflatex: compile_pdflatex
	mv $(DOCUMENT)-pdflatex.pdf ../pdf/$(DOCUMENT).pdf

compile_pdflatex: convert_mermaid convert_dot
	pdflatex $(MODE) $(DOCUMENT) | texlogfilter --no-box
	bibtex $(DOCUMENT)
	pdflatex $(MODE) $(DOCUMENT) | texlogfilter --no-box
	pdflatex $(MODE) $(DOCUMENT) | texlogfilter --no-box
	mv $(DOCUMENT).pdf $(DOCUMENT)-pdflatex.pdf

lualatex: compile_lualatex
	mv $(DOCUMENT)-lualatex.pdf ../pdf/$(DOCUMENT).pdf

compile_lualatex: convert_mermaid convert_dot
	lualatex $(MODE) $(DOCUMENT)
	bibtex $(DOCUMENT)
	lualatex $(MODE) $(DOCUMENT)
	lualatex $(MODE) $(DOCUMENT)
	mv $(DOCUMENT).pdf $(DOCUMENT)-lualatex.pdf

switch_to_hungarian:
	sed -i "s|^\\\input{include/thesis-en}|%\\\input{include/thesis-en}|" $(DOCUMENT).tex
	sed -i "s|^%\\\input{include/thesis-hu}|\\\input{include/thesis-hu}|" $(DOCUMENT).tex

test_hu:
	${MAKE} clean compile_xelatex
	${MAKE} clean compile_pdflatex
	${MAKE} clean compile_lualatex
	mv $(DOCUMENT)-xelatex.pdf ../pdf/$(DOCUMENT)-xelatex-hu.pdf
	mv $(DOCUMENT)-pdflatex.pdf ../pdf/$(DOCUMENT)-pdflatex-hu.pdf
	mv $(DOCUMENT)-lualatex.pdf ../pdf/$(DOCUMENT)-lualatex-hu.pdf

switch_to_english:
	sed -i "s|^\\\input{include/thesis-hu}|%\\\input{include/thesis-hu}|" $(DOCUMENT).tex
	sed -i "s|^%\\\input{include/thesis-en}|\\\input{include/thesis-en}|" $(DOCUMENT).tex

test_en:
	${MAKE} switch_to_english
	${MAKE} clean compile_xelatex
	${MAKE} clean compile_pdflatex
	${MAKE} clean compile_lualatex
	mv $(DOCUMENT)-xelatex.pdf ../pdf/$(DOCUMENT)-xelatex-en.pdf
	mv $(DOCUMENT)-pdflatex.pdf ../pdf/$(DOCUMENT)-pdflatex-en.pdf
	mv $(DOCUMENT)-lualatex.pdf ../pdf/$(DOCUMENT)-lualatex-en.pdf
	${MAKE} switch_to_hungarian

switch_to_singlesided:
	sed -i "s|^%\\\documentclass\[11pt,a4paper,oneside|\\\documentclass[11pt,a4paper,oneside|" $(DOCUMENT).tex
	sed -i "s|^\\\documentclass\[11pt,a4paper,twoside|%\\\documentclass[11pt,a4paper,twoside|" $(DOCUMENT).tex

switch_to_duplex:
	sed -i "s|^\\\documentclass\[11pt,a4paper,oneside|%\\\documentclass[11pt,a4paper,oneside|" $(DOCUMENT).tex
	sed -i "s|^%\\\documentclass\[11pt,a4paper,twoside|\\\documentclass[11pt,a4paper,twoside|" $(DOCUMENT).tex

test_duplex:
	${MAKE} switch_to_duplex
	${MAKE} clean compile_xelatex
	${MAKE} clean compile_pdflatex
	${MAKE} clean compile_lualatex
	mv $(DOCUMENT)-xelatex.pdf ../pdf/$(DOCUMENT)-xelatex-duplex.pdf
	mv $(DOCUMENT)-pdflatex.pdf ../pdf/$(DOCUMENT)-pdflatex-duplex.pdf
	mv $(DOCUMENT)-lualatex.pdf ../pdf/$(DOCUMENT)-lualatex-duplex.pdf
	${MAKE} switch_to_singlesided

test: test_hu test_en test_duplex
	echo

clean:
	echo Cleaning temporary files...
	rm -f *.aux *.dvi *.thm *.lof *.log *.lot *.fls *.out *.toc *.bbl *.blg

clean_mermaid:
	@echo "Cleaning generated PDF files..."
	@if [ -d "./figures" ]; then \
		cd ./figures && \
		for file in *.mmd; do \
			if [ -f "$$file" ]; then \
				rm -f "$${file%.mmd}.pdf"; \
			fi; \
		done; \
	fi

clean_dot:
	@echo "Cleaning generated PDF files from DOT..."
	@if [ -d "./figures" ]; then \
		cd ./figures && \
		for file in *.dot; do \
			if [ -f "$$file" ]; then \
				rm -f "$${file%.dot}.pdf"; \
			fi; \
		done; \
	fi
