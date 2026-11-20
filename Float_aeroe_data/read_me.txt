SGAV_provor float - reduced CTD + oxygen data (Aeroe).

Profile_Data contains per-station data (surface time, lon, lat). Data
contains every CTD/oxygen sample at depth.

The two files link on "Profile": Profile==X is the same station in both.

"Stage" in Data marks the float phase: descending=190, drifting/parking=290,
ascending=590, >600 = surface. Bottom (park) data = Stage==290.

Columns: PRES = pressure (dbar); Depth = metric depth (m, positive down);
TEMP (degC); PSAL (practical salinity);
DO_umolKg, DO_mgL           - dissolved oxygen, RAW (umol/kg and mg/L);
DO_umolKg_adj, DO_mgL_adj   - dissolved oxygen DRIFT-CORRECTED (optode sensitivity
  drift removed via a time-varying gain anchored on NOVANA surface-O2 bottles);
Chla_adjusted (mg/m3, Chl-a with BGC-Argo dark-count + NPQ correction,
  doi 10.13155/35385; area-specific slope SCALE_CHLA not applied);
Bscat (m-1, TRIDENTE optical backscatter); Fdom (TRIDENTE fluorescent
  dissolved organic matter, relative units); Nitrate (uM, from SUNA);
Sulfide          - SUNA UV-residual hydrogen-sulfide PROXY (relative, UNCALIBRATED);
Sulfide_mgL_adj  - calibrated sulfide (mg/L): proxy scaled to a NOVANA sulfide
  sample and set to 0 where O2 > 1 uM (free sulfide only in anoxic water, Meyer
  et al. 2018). Rough 2-point calibration - PRELIMINARY until the final cal.
