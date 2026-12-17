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
	countries \
	activities \
	code-to-isicrev4 \
	area-to-country-iso3

# Derived regional memberships: NOT part of `all`. The query emits only rows whose
# review column reads "accepted", so building this target is inert until reviewed.
EXTRA_NAME = area-to-country-iso3.extra

TARGET_DIR = target
TTL_FILES = $(addprefix $(TARGET_DIR)/,$(addsuffix .ttl,$(CSV_NAMES)))
SNAPSHOT_DIR = snapshot

.PHONY: all clean help snapshot extra

all: $(TTL_FILES) ## Generate all RDF files (excludes the review-gated extra mapping)

$(TARGET_DIR):
	mkdir -p $@

$(TARGET_DIR)/%.ttl: %.csv %.tarql.rq | $(TARGET_DIR)
	$(TARQL) /data/$*.tarql.rq /data/$*.csv $(TARQL_OUTPUT_ARGS) > $@.tmp
	mv $@.tmp $@

extra: $(TARGET_DIR)/$(EXTRA_NAME).ttl ## Build derived area→country edges (only review=accepted rows are emitted)

snapshot: $(TTL_FILES) ## Build all RDF and publish copies into snapshot/ (overwrites previous copies)
	@mkdir -p $(SNAPSHOT_DIR)
	@for f in $(notdir $^); do \
	  cp $(TARGET_DIR)/$$f $(SNAPSHOT_DIR)/$$f.tmp; \
	  mv -f $(SNAPSHOT_DIR)/$$f.tmp $(SNAPSHOT_DIR)/$$f; \
	done

clean: ## Remove generated RDF files
	rm -f $(TTL_FILES) $(addsuffix .tmp,$(TTL_FILES))
	rm -f $(TARGET_DIR)/$(EXTRA_NAME).ttl $(TARGET_DIR)/$(EXTRA_NAME).ttl.tmp
	rmdir $(TARGET_DIR) 2>/dev/null || true

help: ## Show available targets and engines
	@printf '%s\n' \
		'make              # Generate all RDF with rpt (default)' \
		'make ENGINE=rpt   # Use aksw/rpt:2.0.0-rc7 sansa tarql' \
		'make ENGINE=tarql # Use mikulas/tarql with UTF-8 input' \
		'make extra        # Build derived area→country edges (review-gated; not part of all)' \
		'make snapshot     # Build all RDF and publish copies into snapshot/' \
		'make clean        # Remove generated RDF files'
