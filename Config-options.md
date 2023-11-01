# Overview

This page gives details for the different PyCam config options that can be set in a config .yml file.

# Options

## Pyplis worker

### General
**img_dir** - Location of the images to be processed  
**dark_img_dir** -  Location of the dark image(s), used for calibration  
**bg_A_path** - Location of ...  
**bg_B_path** - Location of ...  
**cell_cal_dir** - Location of ...  
**cal_type_int** - Type of claibration to use: 0 = Cell, 1= DOAS, 2 = Cell and DOAS (cell used to adjust FOV sensitivity), 4 = Preloaded coefficients  
**use_light_dilution** - Flag to use Light Dilution in Pyplis processing  
**min_cd** - Minimum column density amount (?)  
**plot_iter** - Flag for updating plots iteratively as each image processed  
**img_buff_size** - (?)  
**save_opt_flow** - (?)  
**time_zone** - Time zone offset adjustment  

### Start-up object loading
**pcs_lines** - Location of saved PCS/ICA line files   
**img_registration** - Location of saved image registration file  
**dil_lines** - (?)  

### Processing save settings
**save_img_aa** - Flag for (?)   
**save_img_cal** - Flag for (?)  
**save_img_so2** - Flag for (?)  
**save_doas_cal** - Flag for (?)  

### Plume background model
**bg_mode** - Background model type  
**auto_param_bg** - (?)  
**use_vign_corr** - Flag for vignette correction   
**polyfit_2d_mask_thresh** - (?)  
**ref_check_lower** - (?)  
**ref_check_upper** - (?)  
**ref_check_mode** - (?)  
**auto_bg_cmap** - (?)  

### DOAS calibration and DOAS-AA calibration
**doas_cal_adjust_offset** - Flag for (?)  
**maxrad_doas** - (?)  
**remove_doas_mins** - (?)  
**doas_recal** - (?)  
**doas_fov_recal_mins** - (?)  
**doas_fov_recal** - (?)  
**fix_fov** - Flag for (?)  
**max_doas_cam_dif** - (?)  
**polyorder_cal** - (?)  

### Optical flow
**pyr_scale** - (?)  
**levels** - (?)  
**winsize** - (?)  
**iterations** - (?)  
**poly_n** - (?)  
**poly_sigma** - (?)  
**min_length** - (?)  
**min_count_frac** - (?)  
**hist_dir_gnum_max** - (?)  
**hist_dir_binres** - (?)  
**hist_sigma_tol** - (?)  
**use_roi** - Use specific ROI for optical flow  
**roi_abs** - Location of ROI  
**flow_glob** - Flag for (?)  
**flow_raw** - Flag for (?)  
**flow_histo** - Flag for (?)  
**flow_hybrid** - Flag for (?)  
**use_multi_gauss** - Flag for (?)  
**cross_corr_recal** - (?)  

### Light dilution
**ambient_roi** - (?)  
**I0_MIN** - (?)  
**tau_thresh** - (?)  
**dil_recal_time** - (?)  
**default_cam_geom** - (?)  

## DOAS worker
**doas_method** - Choice of doas method ("doas" or "ifit")  
**spec_dir** - Location of spectrometer files  
**dark_spec_dir** - Location of dark spectrometer files  
**ld_lookup_1** - (?)  
**ld_lookup_2** - (?)  
**ILS_path** -  Location of ILS (?) file  
**use_light_dilution_spec** -  Flag for (?)  
**grid_max_ppmm** - (?)  
**grid_increment_ppmm** - (?)  
**spec_recal_time** - (?)  