.DEFAULT_GOAL := help

help: ## Show available goals and engine options (default)
	@printf '%s\n' 'Usage: make [goal] [ENGINE=rpt|tarql]' '' 'Goals:'
	@awk 'BEGIN {FS = ":.*## "} /^[a-zA-Z_-]+:.*## / {printf "  %-12s %s\n", $$1, $$2}' $(MAKEFILE_LIST)
	@printf '%s\n' '' 'Engines:' \
		'  ENGINE=rpt    Docker aksw/rpt:2.0.0-rc7 (default)' \
		'  ENGINE=tarql  Docker mikulas/tarql with UTF-8 input'

ENGINE ?= rpt

RPT_TARQL = docker run --rm -i -v "$(CURDIR):/data" aksw/rpt:2.0.0-rc7 sansa tarql
ORIGINAL_TARQL = docker run --rm -i -v "$(CURDIR):/data" mikulas/tarql -e utf-8

ifeq ($(ENGINE),rpt)
TARQL = $(RPT_TARQL)
TARQL_OUTPUT_ARGS = --out-format turtle/blocks
else ifeq ($(ENGINE),tarql)
TARQL = $(ORIGINAL_TARQL)
TARQL_OUTPUT_ARGS =
else
$(error ENGINE must be either rpt or tarql)
endif

CSV_NAMES = \
	sectors \
	code-to-isicrev4 \
	industry-aggregate-labels \
	industry-aggregate-code-to-isicrev4divisions

TARGET_DIR = target
TTL_FILES = $(addprefix $(TARGET_DIR)/,$(addsuffix .ttl,$(CSV_NAMES)))
SNAPSHOT_DIR = snapshot

.PHONY: all clean help snapshot

all: $(TTL_FILES) ## Generate all RDF files

$(TARGET_DIR):
	mkdir -p $@

$(TARGET_DIR)/%.ttl: %.csv %.tarql.rq | $(TARGET_DIR)
	$(TARQL) /data/$*.tarql.rq /data/$*.csv $(TARQL_OUTPUT_ARGS) > $@.tmp
	mv $@.tmp $@

snapshot: $(TTL_FILES) ## Build all RDF and publish copies into snapshot/ (overwrites previous copies)
	@mkdir -p $(SNAPSHOT_DIR)
	@for f in $(notdir $^); do \
	  cp $(TARGET_DIR)/$$f $(SNAPSHOT_DIR)/$$f.tmp; \
	  mv -f $(SNAPSHOT_DIR)/$$f.tmp $(SNAPSHOT_DIR)/$$f; \
	done

clean: ## Remove generated RDF files
	rm -f $(TTL_FILES) $(addsuffix .tmp,$(TTL_FILES))
	rmdir $(TARGET_DIR) 2>/dev/null || true
