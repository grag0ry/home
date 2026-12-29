include ../../common.mk

$(call dl,https://opencode.ai/update/api/latest/cli/opencode/opencode-linux-x64.tar.gz,opencode_linux_amd64.tar.gz)

opencode: opencode_linux_amd64.tar.gz
	tar xzf "$<" opencode
	touch "$@"

.PHONY: build
build: opencode

$(call install,00755,opencode,.local/bin/opencode)

$(call update-simple)

.PHONY: clean
clean:
	$(RM) opencode opencode_linux_amd64.tar.gz
