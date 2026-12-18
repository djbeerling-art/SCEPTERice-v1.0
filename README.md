# SCEPTERice v1.0

Frozen code for the riceland enhanced-weathering study (SCEPTER paddy model, version v25b with dynamic Fe return).
Built from SCEPTER (upstream licence in LICENSE). This snapshot contains code and model inputs only.

- Model source: scepter.f90 (md5 613fa2e834e4e96957bf454f34fba2a5), unchanged from the source that built the production executable scepter_paddy_v25.
- Build: makefile_paddy_fast (md5 77152edbb0b2c9447965ba989e9c65c1), see stanage_handoff/slurm/build.sh.
- Calibration: paddy/krxn_calibrated_v25b.in
- Run options: stanage_handoff/v25_options.env; entry points stanage_handoff/slurm/arch_pack.sbatch, stanage_handoff/run_arch_v22.sh, paddy/multiyear/run_chain.sh. Dynamic Fe return with FERET=1.
- Archetypes: stanage_handoff/arch_150 (602 archetypes, baseline climate files in clim/, upscaling validation in validation/, future-climate archetype tables).
- Per-year transient future-climate files (clim/<case>/<arch>_y<N>.csv) are not included; paddy/global/transient_clim.py regenerates them from the archetype tables.
- Large global input data (data/global/, ~143 MB) are deposited separately on Zenodo.
- Time stepping: runs use SCEPTER's adaptive time step (switch "time step fixed" = false), whose maximum step is rescaled by the wall-clock time of each step. Repeat runs with identical inputs can therefore differ slightly; set dt_fix='true' in make_inputs.get_input_switches for reproducible fixed-step runs.

Source revision: frozen from development commit 13812a65.
