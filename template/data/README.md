# Data management

When data arrives, register in manifests/ per dataset and version: source, licence scope, date, file list, byte sizes, SHA-256, storage location, format and key metadata (e.g. coordinate system, resolution, modality alignment, missing values) and labels. Record the split unit, random seed, sample IDs, leakage checks (including spatial or temporal proximity) and the preprocessing commit.

raw/ is read-only original data, interim/ holds intermediate results, processed/ holds rebuildable training inputs. All three stay local or on an authorised server; the repository keeps shareable manifests and the commands that generate them.
