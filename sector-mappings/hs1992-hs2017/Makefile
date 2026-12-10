.DEFAULT_GOAL := help

help: ## Show available goals and engine options (default)
	@printf '%s\n' 'Usage: make [goal] [ENGINE=rpt|tarql]' '' 'Goals:'
	@awk 'BEGIN {FS = ":.*## "} /^[a-zA-Z_-]+:.*## / {printf "  %-12s %s\n", $$1, $$2}' $(MAKEFILE_LIST)
	@printf '%s\n' '' 'Engines:' \
		'  ENGINE=rpt    Docker aksw/rpt:2.0.0-rc7 (default)' \
		'  ENGINE=tarql  Docker mikulas/tarql with UTF-8 input'

.DELETE_ON_ERROR:
CURL ?= curl
OGR2OGR ?= ogr2ogr
SOURCE_URL := https://unstats.un.org/unsd/classifications/Econ/tables/HS2017toHS1992ConversionAndCorrelationTables.xlsx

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

NAME := hs1992-hs2017
TARGET_DIR := target
SOURCE := $(TARGET_DIR)/resources/source.xlsx
CSV := $(TARGET_DIR)/$(NAME).csv
TTL := $(TARGET_DIR)/$(NAME).ttl
SNAPSHOT_DIR := snapshot
SNAPSHOT := $(SNAPSHOT_DIR)/$(NAME).ttl

.PHONY: all download csv clean distclean help snapshot
all: $(TTL) ## Download, extract CSV and generate RDF
download: $(SOURCE) ## Download the official source into target/resources/
csv: $(CSV) ## Download and extract the mapping CSV into target/

$(TARGET_DIR) $(TARGET_DIR)/resources:
	mkdir -p $@

$(SOURCE): | $(TARGET_DIR)/resources
	$(CURL) --fail --location --retry 3 "$(SOURCE_URL)" -o $@.tmp
	mv $@.tmp $@

$(CSV): $(SOURCE) Makefile | $(TARGET_DIR)
	rm -f $@.tmp.csv
	$(OGR2OGR) -f CSV $@.tmp.csv $< -sql 'SELECT Field2 AS hs1992, Field1 AS hs2017, Field3 AS relationship_2017_to_1992 FROM "Correlation HS17-HS92" WHERE Field1 NOT IN ('"'"'Between'"'"', '"'"'HS 2017'"'"')' -lco STRING_QUOTING=ALWAYS
	mv $@.tmp.csv $@

$(TTL): $(CSV) $(NAME).tarql.rq Makefile
	$(TARQL) /data/$(NAME).tarql.rq /data/$(CSV) $(TARQL_OUTPUT_ARGS) > $@.tmp
	mv $@.tmp $@

snapshot: $(TTL) ## Build RDF and publish a copy into snapshot/ (overwrites previous copies)
	@mkdir -p $(SNAPSHOT_DIR)
	cp $(TTL) $(SNAPSHOT).tmp
	mv -f $(SNAPSHOT).tmp $(SNAPSHOT)

clean: ## Remove all generated files and downloads under target/
	rm -rf $(TARGET_DIR)

distclean: clean ## Alias for clean; remove all generated files and downloads
