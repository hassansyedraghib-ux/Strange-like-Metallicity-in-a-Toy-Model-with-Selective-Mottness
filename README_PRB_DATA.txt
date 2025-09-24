PRB data package for four figure captions.

All files are CSV (comma-separated) with the first line as a header.

CAPTION-1:
  - caption1_panel1_Ac_vs_omega_Tfixed.csv
      columns: omega, Ac_U0.5, Ac_U1.0, Ac_U1.5, Ac_U1.8
      where Ac = -Im G_c(omega)/pi at fixed T bin index 5 (same as figure).
  - caption1_panel2_Af_vs_omega_Tfixed.csv
      columns: omega, Af_U0.5, Af_U1.0, Af_U1.5
      where Af = -Im G_f(omega)/pi at fixed T bin index 5.

CAPTION-2:
  - caption2_panel1_minusImSigc_tot_vs_omega_Tfixed.csv
      columns: omega, -ImSigma_c_tot_U0.5, -ImSigma_c_tot_U1.0, -ImSigma_c_tot_U1.8
  - caption2_panel2_minusImSigf_tot_vs_omega_Tfixed.csv
      columns: omega, -ImSigma_f_tot_U0.5, -ImSigma_f_tot_U1.0, -ImSigma_f_tot_U1.8

CAPTION-3:
  - caption3_panel1_rho_t_vs_T.csv
      columns: T, rho_t_U0.5, rho_t_U1.0, rho_t_U1.5, rho_t_U1.8
      where rho_t = 1/(sigma_up + sigma_f) from the script (array R_T).
  - caption3_panel2_rho_f_over_T2_vs_T.csv
      columns: T, rho_f_over_T2_U0.5, rho_f_over_T2_U1.0, rho_f_over_T2_U1.5, rho_f_over_T2_U1.8
      constructed as R0_xy / T^2; first point (T=0 bin) omitted as in the plot.

CAPTION-4:
  - caption4_scaled_Af_U0.5.csv   (two columns: omega_over_T, Tnu_Af)
  - caption4_scaled_Af_U0.75.csv
  - caption4_scaled_Af_U1.0.csv
  - caption4_scaled_Af_U1.25.csv

Notes:
  * Arrays come from your script variables: OM, T0, AA, R_T, R0_xy, T2, A3..A6, OM3..OM6.
  * Signs follow what is plotted (e.g., Ac = -Im G/pi, -Im Sigma^t are saved directly).
  * Units match the figure axes (omega, T etc.).
