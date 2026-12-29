include ../common.mk

$(call subdir,cargo)
ifneq ($(CFG_LEMONADE_SERVER),)
$(call subdir,lemonade)
endif
ifneq ($(CFG_APP_NNN),)
$(call subdir,nnn)
endif
ifneq ($(CFG_APP_FZF),)
$(call subdir,fzf)
endif
ifneq ($(CFG_APP_GUM),)
$(call subdir,gum)
endif
ifneq ($(CFG_APP_JQ),)
$(call subdir,jq)
endif
ifneq ($(CFG_APP_GLOW),)
$(call subdir,glow)
endif
ifneq ($(CFG_APP_PANDOC),)
$(call subdir,pandoc)
endif
ifneq ($(CFG_APP_OPENCODE),)
$(call subdir,opencode)
endif
ifneq ($(CFG_APP_SSHSEAL),)
$(call subdir,sshseal)
endif
ifneq ($(CFG_APP_HMACSEAL),)
$(call subdir,hmacseal)
endif
