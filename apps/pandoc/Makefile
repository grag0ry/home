include ../../common.mk

.PHONY: clean
clean:
	$(RM) pandoc pandoc_linux_amd64.tar.gz

pandoc_linux_amd64.tar.gz:
	$(call github-assets,jgm/pandoc,$@,pandoc-.*-linux-amd64\.tar\.gz$$)

pandoc: pandoc_linux_amd64.tar.gz
	tar xzf "$<" --strip-components=2 --wildcards '*/bin/pandoc'
	touch "$@"

.PHONY: build
build: pandoc

$(call install,00755,pandoc,.local/bin/pandoc)

$(call update-simple)
