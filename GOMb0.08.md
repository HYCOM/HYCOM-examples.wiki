## GOMb0.08 or how to set-up a regional configuration nested in a global domain


The GOMb0.08 configuration is a regional domain with a Mercator grid of 1/12º horizontal resolution of 263 by 193 points. The grid is a subregion of the Global 1/12º HYCOM grid GLBb0.08. The bottom topography is derived from GSHHS Shoreline, GEBCO 30-sec and NGDC 6-sec Coastal Relief. 

_Where to find the input data for GOMb0.08?_   
All the files needed for this configuration can be downloaded from the HYCOM server, see the _~/HYCOM_examples/GOMb0.08/datasets/get_datasets.csh_. Note that if you want to re-create the files for practice, you will also need the GLBb0.08 datasets, i.e. see _~/HYCOM_examples/GLBb0.08/datasets/get_datasets.csh_.
To run a simulation with tides, the GLBp0.08 datasets are needed, see _~/HYCOM_examples/GLBp0.08/datasets/get_datasets.csh_.

_What is in GOMb0.08?_   
In the GOMb0.08 directory, 12 subdirectories are provided:   

**GOMb0.08/archive** contains scripts to manipulate/convert outputs of HYCOM.  

**GOMb0.08/datasets** contains a script to download the domain-dependent atmospheric forcing, initial conditions, topography and grid. (N.B.: you can create most of them from the non domain-dependent files, i.e. _~/HYCOM-examples/datasets_, and the scripts provided in the GOMb0.08 directory). To run with tides, uncomment related datasets marked "for tidal simulation". 

**GOMb0.08/expt_01.0** is an example of running directory with no atmospheric forcing (to create a restart template file).  

**GOMb0.08/expt_01.1** is an example of running directory starting from a restart, using _CFSR_ atmospheric forcing and nested into the Global HYCOM reanalysis (53X). This experiment is used to create a Montgomery potential offset.  

**GOMb0.08/expt_01.2** is a twin of _expt_01.1_, using the Montgomery potential offset created from _expt_01.1_ in order to convert archive variables _montg1_ into steric SSH and _pbavg/rho\_0 = srfhgt-montg1_ into non-steric SSH. See **section 5** for more details.  

**GOMb0.08/expt_01.3** is a twin of _expt_01.2_ with tides. See **section 8** for more details.

**GOMb0.08/force** contains example scripts to create domain-dependent wind-stress offset, rivers and chlorophyll files. (N.B.: requires forcing products downloaded from _~/HYCOM-examples/datasets/get_datasets.csh_).  

**GOMb0.08/meanstd** contains scripts to calculate the mean, standard deviation and square of HYCOM archives.  

**GOMb0.08/ports** contains scripts to check the ports position for nesting and create tidal ports files.   

**GOMb0.08/postproc** contains scripts called at the end of simulation to create mean files, converts to Netcdf and other examples.  

**GOMb0.08/relax** contains scripts to create initial conditions, velocity diffusion, bottom drag etc ... files.  

**GOMb0.08/topo** contains scripts to create the grid, topography and the multi-processor partitioning.


### For the archive, meanstd and postproc scripts to work automatically after the run, review the paths, OS and PBS queues parameters in each directory.

## 1. Creation of the grid and topography files. 

Topo and grid files are available for this configuration on the HYCOM server at:  
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/topo.tar.gz    
Most of them can be recreated with the scripts available in this example.  

To create the GOMb0.08 grid, use the regional.grid.csh script in _GOMb0.08/topo_. Edit the dataset path (_DS_) and the HYCOM-tools path (_TOOLS_) then run the script.   

It is advisable to make the sub-region bathymetry and coastline exactly consistent with the coarser enclosing region, both on the open boundary and in the relaxation buffer zone.  Everywhere else the bathymetry and coastline can be optimized for the higher resolution.  For example, to create the GOMb0.08 bathymetry do the following:

a)	Generate the best possible fine grid bathymetry and coastline everywhere, in this case _GOMb0.08/datasets/topo/depth_GOMb0.08_04.[ab]_.  This is from 94m which in turn is depth_GOMb0.01_04bs17m subregioned to GOMb0.08 via isuba_topog.  Normally, the best bathymetry is from GEBCO (say) and so we also provide depth_GOMb0.08_19.csh and depth_GOMb0.08_20_fill-shrink-clip-smooth.csh as examples of how to do this.  GEBCO_2019 is the last version that provides sub-meter resolution in shallow
water, so we don't recommend more recent versions.  Note that depth_GOMb0.08_20 may need additional editing (e.g. landfill) and it is provided as an example of the process, it has not been used in a model run.

b)	Interpolate the coarse enclosing bathymetry to the nested region using _TOOLS/subregion/src/isub_topog_.  The script is _GLBb0.08/subregion/depth_GOMb0.08_09m11s.csh_, and it produces _GOMb0.08/datasets/topo/depth_GOMb0.08_09m11s.[ab]_.  **N.B.**: This bathymetry will be used to produce the nest files.  

c)	Since the domain is one-way nested into a global domain, HYCOM requires that the last p-point in i and j to be land. To do that, use _GOMb0.08/topo/depth_GOMb0.08_09m11_landmask.csh_ to produce _GOMb0.08/datasets/topo/depth_GOMb0.08_09m11.[ab]_.  Adding these edge points as land may cause issues for other land points very close to the boundary, which are typically fixed by setting them to land as well.  

d)	Merge the two bathymetries (04,09m11) using _TOOLS/topo/src/topo_merge_, which selects the coarse depths and coastline in the buffer zone, a combination "near" the buffer zone, and the fine depths and coastline everywhere else. The script is _GOMb0.08/topo/depth_GOMb0.08_07_merge.csh_ and it produces the final bathymetry: _GOMb0.08/datasets/topo/depth_GOMb0.08_07.[ab]_.  It is possible that one of the input bathymetries will need iterating (modifying) to get a good result near the open boundaries.  

e)	Setup the open boundaries in ports.input (**section 5C**), and check their position by running _GOMb0.08/ports/011/ports_map.csh_.  Do this now, because some port errors are best fixed by modifying the land/sea boundary, and many of the subsequent files depend on the final _depth_GOMb0.08_07.[ab]_.  

<img src="https://github.com/HYCOM/HYCOM-docs/blob/master/Images/Wiki/bathy_gomb08_09m11svs07.png" width="800" />    

  
## 2. Creation of the initial condition files and invariants

Relax and invariants files are available for this configuration on the HYCOM server at:    
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/relax_010.tar.gz  
Most of them can be recreated with the scripts available in this example.

To create the initial conditions of your run, as well as the relaxation mask for the nest, go to _GOMB0.08/relax/_ and edit _EXPT.src_ to your need. Here, we defined the dataset path as _DS_ and the HYCOM-tools path as _TOOLS_.   

The initial condition files (_relax_tem.[ab]_, _relax_sal.[ab]_, and _relax_int.[ab]_) are 12-month file of the state of the ocean based on a climatology of your choice and interpolated horizontally and vertically on the grid of your domain.  The process is divided in two phases: First interpolate (WOA13_HYCOM, WOA18_HYCOM or PHC3_HYCOM see _~/HYCOM-examples/datasets/get_datasets.csh_ to download) climatology to the HYCOM horizontal grid but keeping the original z-grid in the vertical (see _GOMb0.08/relax/z_woa13.csh_, _GOMb0.08/relax/z_woa18.csh_ and _GOMb0.08/relax/z_levitus.csh_).  The interpolated climatology is defined at all grid points (including land and below the ocean floor),  and the output potential density can be sigma0 or sigma2, but note that we now typically leave the profile unstable (ICTYPE=4) and use the resulting salinity and potential temperature fields in the next step. 

Then convert to the hybrid climatology required for a particular HYCOM simulation (see _GOMb0.08/relax/relax.csh_).  The region and simulation specific environment variables are in _GOMb0.08/relax/EXPT.src_.  The required input file, _GOMb0.08/relax/blkdat.input_, can be created from _GOMb0.08/expt_01.0/blkdat.input_. The output data sets are climatological interface depth (_relax_int.[ab]_), potential temperature (_relax_tem.[ab]_) and salinity (_relax_sal.[ab]_) fields for the specified set of isopycnal layers and the specified set of minimum near-surface layer thicknesses.

To create spatially varying velocity diffusion (_veldf2.[ab]_), edit and run the _veldf2.csh_ to produce _veldf2_20.[ab]_; link these files to _veldf2.[ab]_. Additional scripts such as iso_sigma.csh (spacially varying target density, _iso_sigma.[ab]_, to be produced before running _relax.csh_ if needed), _sefold.csh_ (spatially varying SSS relaxation e-folding time files, _sefold.[ab]_), _tbaric.csh_(thermobaricity correction files, tbaric.[ab]) and spatially varying thickness diffusion (_thkdf4.[ab]_) are available in this example but not used. 

A 2-D relaxation mask is also required for any HYCOM simulation that uses lateral boundary nudging or nesting.  It is typically zero everywhere except the boundary regions where relaxation is to be applied.  In the boundary regions it is the relaxation scale factor (1/seconds).  The program _TOOLS/relax/src/rmu_linear.f_ can be used to specify the boundary relaxation zones, see _GOMb0.08/relax/nest_rmu_linear.csh_.  Input is up to 99 individual patches and the associated e-folding time in days (which is converted internally to 1/e-folding-time-in-seconds for assignment to _rmu_). Similarly to the previous scripts, edit _nest_rmu_linear.csh_ and run it to produce _DS/relax/010/nest_rmu.[ab]_.   It is easy to get the patches wrong, so _nest_rmu_invday.[ab]_ is also produced with the e-folding time in days.  This can be plotted to confirm the relaxation zones.

For this particular example, we also provided the script to create spatially varying bottom drag (_cb.[ab]_) and the surface salinity limiter (_relax.sssrmx.[ab]_). See _GOMb0.08/relax/DRAG_ and _GOMb0.08/relax/SSSRMX_, edit the respective scripts and run them to get _cb_07_10mm.[ab]_ and _sssrmx_m0p5psu.[ab]_ in _DS/relax/DRAG_ and _DS/relax/SSSRMX_, respectively. These files are also available on the HYCOM server at:       
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/relax_DRAG.tar.gz       
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/relax_SSSRMX.tar.gz    

## 3. Creation of the forcing files

Invariants forcing files are available for this configuration on the HYCOM server at:     
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/force_offset.tar.gz       
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/force_rivers.tar.gz       
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/force_seawifs.tar.gz       
All of them can be recreated with the scripts available in _GOMb0.08/force/offset_, _GOMb0.08/force/rivers_ and GOMb0.08/force/seawifs. **N.B.** the seawifs scripts requires the download of a chlorophyll observation file, see _~/HYCOM-examples/datasets/get_datasets.csh_. For all scripts, edit the paths and run the scripts.   

In this example, we provide _CFSR_ and _CFSv2_ forcing from the HYCOM server but subregioned to an extended Gulf of Mexico region. The interpolation to the GOMb0.08 domain is done on-the-fly when running _expt_01.1_ or _expt_01.2_ with MAKE_FORCE = 1 in _GOMb0.08/expt_01.1/EXPT.src_.     
See _~/HYCOM-examples/datasets/get_datasets.csh_ to download these files (_CFSR_GOM.tar.gz_ (1994 to 2010) and _CFSv2_GOM.tar.gz_ (2011-2018)).

## 4. Get the latest source code

The HYCOM sources can be cloned directly from GitHub in _~/HYCOM-examles/GOMb0.08/src_2.3.01_relo_mpi_:    
``git clone --recursive https://github.com/HYCOM/HYCOM-src.git ~/HYCOM-examples/GOMb0.08/src_2.3.01_relo_mpi``   

For a smooth run, we suggest using these particular CPP flags for compilation in _Make.csh_ (See the [HYCOM-src wiki page](https://github.com/HYCOM/HYCOM-src/wiki/Compilation-(Make)) for more compilation details):      
>setenv OCN_SIG  -DEOS_SIG2 ## Sigma-2    
>setenv OCN_EOS -DEOS_17T ## EOS 17-term       
>setenv OCN_MISC "-DMOMTUM4_CFL -DRDNEST_MASK -DLATBDT_NPLINE3"   

## 5. Preparing files for running a nested configuration

In this examples, the nest files are created from the monthly global HYCOM reanalysis (https://www.hycom.org/dataserver/gofs-3pt1/reanalysis) files available on the HYCOM server (see _~/HYCOM-examples/datasets/get_datasets.csh_) and necessitate the grid and bathymetry of GLBb0.08; see _~/HYCOM-examples/GLBb0.08/datasets/get_datasets.csh_).    

### A) Create the nest files

If you do not want to re-create the nest files, download them directly at:    
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/subregion.tar.gz      


The GOMb0.08 configuration is a sub-region of GLBb0.08 at the same resolution, and this section illustrates how to nest a subregion in a larger HYCOM model region (Note that this example is also valid for nesting to any finer horizontal resolution). 

The GOMb0.08 HYCOM model does not "know" about the GLBb0.08 domain. It expects a sequence of GOMb0.08  input archive files to supply the data needed for the boundary conditions.  In fact, there are two distinct sets of boundary conditions:        
a) relaxation to T/S/p/u/v in a buffer zone, and  b) application of depth averaged flow at the open boundary.   
Both are input from archive files, however T/S/p/u/v is only available from full 3-D archive files and depth averaged flow is also available from surface archive files. So, archive input for depth averaged flow could be more frequent than for T/S/p/u/v.   
    
The nested domain must be (the same resolution as or) finer than the original. Don't forget to allow for the fact that the buffer zone (typically at least 10 coarse grid points defined by _relax/010/nest_rmu.[ab]_) should probably be outside the region of high interest.

To facilitate the interpolation from the coarser to the finer domain, we first create an index map file between the 2 domains. In _~HYCOM-examples/GLBb0.08/subregion_, edit _gmapi.csh_ and produce _GOMb0.08/datasets/topo/regional.gmapi_GLBb0.08.[ab]_.   
   
Then create the monthly nest files interpolated on the sub-region grid by editing the different paths of _nest.csh_ and running it. Note that the bathymetry used to produce the nest files is the one with the same mask as GLBb0.08 over the region (i.e. _depth_gomb0.08_09m11s.[ab]_). You should now have 12 nest files in your scratch:      
 _GOMb0.08/datasets/subregion/archm.1994\_??\_2015\_??.[ab]_

To be recognized by HYCOM, these files will be copied in your scratch _GOMb0.08/expt_01.1/data/nest_ and renamed by _GOMb0.08/expt_01.1/011_nest_link.csh_ in  _GOMb0.08/expt_01.1/011.csh_ to fit the time period you are running.   

### B) How to turn on the nest options in HYCOM

Nesting options are turn on by setting the blkdat variable _'lbflag'_ to 2 (Browning & Kreiss) or 4 (Flather) and the time frequency to update the nest is handled by 2 blkdat input variables, _'bnstfq'_ and _'nestfq'_, set in our examples to -30.5 for monthly mean archive files, see _GOMb0.08/expt_01.1/blkdat.input_: 


      -30.5   'bnstfq' = number of days between baro nesting archive input     
      -30.5   'nestfq' = number of days between 3-d  nesting archive input      
      …         
       2      'lbflag' = lateral barotropic bndy flag (0=none, 1=port, 2=input)


### C) How to set the location of the open-boundaries

The location of barotropic boundaries must be specified in the file _GOMb0.08/expt_01.1/ports.input_:       

        1.1   'sports' = scale factor for nested velocity (typically 1.0)
        6     'nports' = number of boundary port sections
        3     'kdport' = port orientation (1=N, 2=S, 3=E, 4=W)
      251     'ifport' = first i-index
      251     'ilport' = last  i-index (=ifport for east/west port)
      105     'jfport' = first j-index
      116     'jlport' = last  j-index (=jfport for north/south port)
        2     'kdport' = port orientation (1=N, 2=S, 3=E, 4=W)
      129     'ifport' = first i-index
      246     'ilport' = last  i-index (=ifport for east/west port)
        2     'jfport' = first j-index
        2     'jlport' = last  j-index (=jfport for north/south port)
        3     'kdport' = port orientation (1=N, 2=S, 3=E, 4=W)
      262     'ifport' = first i-index
      262     'ilport' = last  i-index (=ifport for east/west port)
        6     'jfport' = first j-index
       24     'jlport' = last  j-index (=jfport for north/south port)
        3     'kdport' = port orientation (1=N, 2=S, 3=E, 4=W)
      251     'ifport' = first i-index
      251     'ilport' = last  i-index (=ifport for east/west port)
       60     'jfport' = first j-index
       84     'jlport' = last  j-index (=jfport for north/south port)
        3     'kdport' = port orientation (1=N, 2=S, 3=E, 4=W)
      262     'ifport' = first i-index
      262     'ilport' = last  i-index (=ifport for east/west port)
      121     'jfport' = first j-index
      192     'jlport' = last  j-index (=jfport for north/south port)
        1     'kdport' = port orientation (1=N, 2=S, 3=E, 4=W)
      226     'ifport' = first i-index
      261     'ilport' = last  i-index (=ifport for east/west port)
      193     'jfport' = first j-index
      193     'jlport' = last  j-index (=jfport for north/south port)

The 1st line is sports, which specifies a scale factor to be applied to the barotropic velocity on the open boundary.  It is optional (not present in most existing ports.input files), with a default of 1.0 (no scaling). We are using 1.1 to get better agreement with Florida Current observed transport. This is for 6 open boundaries, 1 in the northern, 1 in the southern and 4 in the eastern edge of the region rectangle.     
These were initially positioned based on  _GOMb0.08/datasets/topo/depth_GOMb0.08_07_map.log_.  However this is showing the p-grid (cell centers) but northern and southern boundaries are actually specified on the v-grid (since v-velocity is normal to these boundaries), and similarly eastern and western boundaries are specified on the u-grid.     
Each boundary location is a grid point just outside the model region.  Correctly positioned open boundaries appear as *'s on the _iu_ and _iv_ maps printed in the model run .log file. You can also check their position by running _GOMb0.08/ports/011/ports_map.csh_ (Note that the _011_ corresponds to the experiment number).  If the boundary locations are mis-specified the model will stop and the _iu_ and/or _iv_ maps will contain 9's instead of *'s at the locations that are in error.  Some errors (e.g. boundaries that are too short) can't be detected by HYCOM, so always check the _iu_ and _iv_ maps when initially configuring a nested domain.

Note that the nesting buffer zone relaxation is completely independent of climatology buffer zone relaxation.  Both could be active in the same model run.  Nesting barotropic boundary conditions cannot be used in combination with port (_lbflag=1_), specified inflow/outflow forcing.

        
### D) How to create a restart file from the GLBb0.08 suitable for GOMb0.08 

To make the subregion simulation is as close as possible from the global one, it is better to start from a global simulation ocean state instead of from rest. In this example, we want to run the GOMb0.08 from year 1994 to 2015 nested in a 12-month climatology of the 1994-2015 HYCOM reanalysis. So we create a restart file for GOMb0.08 derived from January 1994 HYCOM GLBb0.08.  A monthly mean initial state isn’t the best option, but it is available on the dataserver.  A daily mean archive would be better, and a snapshot archive (an archv file) would be best.  Note that a snapshot archive can be extracted from a restart file if you have one for the outer model.

To create the restart file:    

a) Download the HYCOM reanalysis for January 1994 (see _~/HYCOM-examples/datasets/get_datasets.csh_). 
   
b) Go to _GLBb0.08/subregion_ and edit _subregion_jan1.csh_. Note that the subregion topography is _07_ and not _09m11s_ to match GOMb0.08 bathymetry. We then produce _GOMb0.08/datasets/subregion/archm.1994_01.[ab]_.    

To convert this archive file into a restart file using _~/HYCOM-tools/archive/src/archv2restart.f_, an existing restart file is required.  If none is available, use the climatological relax files produce in 2) and run without forcing for 1 day to create a restart (see _GOMb0.08/expt_01.0_). Once a restart is available,

c) Go to _GOMb0.08/archive_ and edit _archv2restart_start.csh_ to produce _restart_094a.[ab]_. (**Note** that the restart template is _restart_001b.a_).  

## 6. Generate a Montgomery potential offset

When HYCOM is run with _sshflg=2_ the Montgomery potential is offset so that _montg1_ in an archive file represents steric SSH.  This makes tidal analysis easier since non-steric SSH (including tides) is _srfhgt-montg1_. 

To create this offset:    
a) run the model for 1 to 5 years with _sshflg=0_ (see _GOMb0.08/expt_01.1/_).      
b) use or produce the yearly or multi-year mean archive of the simulation (**Note** that the mean is done automatically if mnsqa is set to 1 in _GOMb0.08/expt_01.1/EXPT.src_).     
c) go to _GOMb0.08/archive_ and edit _data2d_archm_montg.csh_ to produce _GOMb0.08/datasets/relax/SSH/relax\_montg\_011\_1994.[ab]_.    

To use this new file in your next experiment (see _GOMb0.08/expt_01.2_), set blkdat variable _sshflg_ to 2. In _expt_01.2_, variable _montg1/g_ has become the steric-SSH and _(ssh-montg1)/g_ the non-steric SSH.


## 7. Generate MPI partitions for GOMb0.08

As in the GLBt0.72 examples, create your partitioning in _GOMb0.08/topo/partit/07_.     
**Note** that _07_ corresponds to the topography number of the bathymetry file (i.e. _depth_GOMb0.08_07.[ab]_ and needs to be in the directory structure for the scripts to work).

a) Run _depth_2d_Ssq.csh_ to generate candidate partitions.     
b) Run _size_S.csh_ to list the partitions in MPI task order (_size_S.lis_).     
c) Run _ppm1.csh_ to softlink to the chosen partitions and make image maps.     
d) Run _resize8.csh_ to set the partition's 1st dimension for better vector performance.    

The resulting partitions are *s8:      

      -rw-r-----.  1 abozec 0375G018  518 Nov 22 19:01 depth_GOMb0.08_07.016s8
      -rw-r-----.  1 abozec 0375G018  614 Nov 22 19:01 depth_GOMb0.08_07.024s8
      -rw-r-----.  1 abozec 0375G018  724 Nov 22 19:01 depth_GOMb0.08_07.030s8
      -rw-r-----.  1 abozec 0375G018  978 Nov 22 19:01 depth_GOMb0.08_07.047s8
      -rw-r-----.  1 abozec 0375G018 1378 Nov 22 19:01 depth_GOMb0.08_07.062s8
      -rw-r-----.  1 abozec 0375G018 1934 Nov 22 19:01 depth_GOMb0.08_07.096s8
      -rw-r-----.  1 abozec 0375G018 2488 Nov 22 19:01 depth_GOMb0.08_07.122s8

These were chosen for 16, 24, 32, or 48 cores per node, but will also work well with 2/4/8/12 cores per node.  Most discard tiles that are entirely over land, and so don't necessarily fill the node.  For example 047s8 is a 8x6 partition with 1 discarded tile, so 1 core will be unused on a 48-core node.  We typically allocate unused cores to the 1st MPI node, but how to do this varies between MPI libraries.    

      > head -n 2 depth_GOMb0.08_07.047s8
        npes   npe   mpe   idm   jdm  ibig  jbig  nreg  minsea  maxsea  avesea
          47     8     6   263   193    36    33     0       1    1089     768

For other domains:    
   
1) Use _partit_arctic_ instead of partit for global tripole grids.     
2) Only tripole grids require _npe_ to be an even divisor of _idm_.     
3) For larger regions the ppm images from _ppmX_ can be scaled down.    


## 8. Preparing files to run with tides

### A) Creating tidal forcing at the boundaries (required TPXO9 data)

Tidal forcing at the boundaries are derived from the OSU TIDAL PREDICTION Software (OTPS 2020) and its atlas, TPXO9_atlas_v3. The software and Atlas can be downloaded after registration via email at _https://www.tpxo.net/tpxo-products-and-registration_. For the GOMb0.08, the  Atlantic 1/12º atlas was used to create the lateral tidal forcing. Examples of scripts to create ports_[auvz].input are given in GOMb0.08/ports/013:

     ports/013/EXPT.src              - define region, bathymetry and expt  
     ports/013/ports_latlon.csh      - generate ports_latlon.input from ports.input  
     ports/013/ports_zuv_AO.csh      - generate ports_?.input from ports_latlon.input  

    
First, create a new experiment (here _expt_01.3_) based on either _expt_01.1_ or _expt_01.2_. Then go to _ports/013_ and edit _EXPT.src_ to point to the right experiment (_013_) and bathymetry (_07_). Then (edit and) run successively _ports_latlon.csh_ and _ports_zuv_AO.csh_. Finally, manually create softlinks to ports_?.input from the expt_ directory. The ports_[azuv].input files are the Real and Imaginary parts for tidal response at open boundary points (from ports_latlon.input).      

Note that if ports_latlon.log indicates that two adjacent points are the same, reorder the ports in ports.input to remove the problem. 
If ports_zuv.log indicates that some points return "Site is out of model grid OR land", these points are not marked as ocean in tpxo9_atlas.  The easiest fix (for a few points next to land) is to remove them from ports.input, i.e. close the boundary there.  If only on u or v, this might be a point that isn't used - so keep it and see what happens.  Otherwise you may have to move the ports further into the ocean by filling one or more rows or columns with land.  The script _ports_map.csh_ will produce a map of where the ports are.

### B) Creating tidal bottom drag and Self Attraction and Loading (S.A.L.) files


The tidal bottom drag and SAL files are given on a 1/12º global grid to be easily interpolated to any regions. Get the different files by editing and running _GLBp0.08/datasets/get_datasets.csh_.
Then to interpolate any files to our GOMb0.08 configuration, a weight file needs to be created. To do so, go to _GLBp0.08/subregion_ and run _gmapi_GOMb0.08.csh_. The resulting files (_regional.gmapi_GLBp0.08.[ab]_) are created in _GOMb0.08/topo_. 

To produce the tidal bottom drag file (_tidal.rh.[ab]_), first interpolate _GLBp0.08/relax/DRAG/JSL.[ab]_ files to the _GOMb0.08/relax/DRAG/JSL.[ab]_ files with _GLBp0.08/subregion/jsl_GOMb0.08.csh_ script. Then in _GOMb0.08/relax/DRAG/_, run successively:  

      JSL_lim24.csh            - minimum e-folding time of 1 day, zero above 10 days  
      JSL_lim24_inv.csh        - convert from 1/s to e-folding time in hours (24-240)  
      tidal.JSLH.07.lim24.csh  - rh, in m/s, for HYCOM  

To produce the SAL tidal file (_tidal.salReIm.[ab]_), again, interpolate first with _GLBp0.08/subregion/tpxo9a_sal_hReIm_GOMb0.08.csh_ and then _GOMb0.08/relax/SAL/tpxo9a_sal_ReIm_07.csh_.

These files are also available on the HYCOM server at:       
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/relax_DRAG_tides.tar.gz       
https://data.hycom.org/pub/GitHub/HYCOM-examples/GOMb0.08/datasets/relax_SAL_tides.tar.gz    

### C) Turning on the tides in blkdat.input

To turn on the tides in blkdat.input:  

       3       'tidflg' = TIDES: tidal forcing flag    (0=none,1=open-bdy,2=bdy&body)  
       2       'tidein' = TIDES: tide field input flag (0=no;1=yes;2=sal)  
    00011111   'tidcon' = TIDES: 1 digit per (Q1K2P1N2O1K1S2M2), 0=off,1=on  
      0.0      'tidsal' = TIDES: scalar self attraction and loading factor  
       1       'tiddrg' = TIDES: tidal drag flag (0=no;1=scalar;2=tensor)  
     500.0     'thkdrg' = TIDES: thickness of tidal drag bottom boundary layer (m)  
      0.25     'drgscl' = TIDES: scale factor for tidal drag (0.0 when tiddrg=0)  
       0       'tidgen' = TIDES: generic time (0=F,1=T)  
      1.0      'tidrmp' = TIDES:            ramp time  (days)  
    33971.0    'tid_t0' = TIDES: origin for ramp time  (model day)  

Here, we have turn on 5 tidal constituents: M2, S2, K1, O1 and N2. We also set a 1 day ramping time for the tides starting on HYCOM day 33971.0 or Jan, 3rd 1994 at 00Z (calendar yrflag=3). 
N.B.: use _~/HYCOM-tools/bin/hycom_ymdh_wind_ to convert date to HYCOM date: 
  
        > echo `echo 1994 01 03 00 3 | ~/HYCOM-tools/bin/hycom_ymdh_wind `   
        > 33971.000 3  








