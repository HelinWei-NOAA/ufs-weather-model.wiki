Welcome to the ufs-weather-model wiki!


Noah MP baseline runs for developer 

(1) download the ufs version used for those baseline runs

% git clone https://github.com/HelinWei-NOAA/ufs-weather-model ufs-weather-model
% cd ufs-weather-model
% git checkout noahmp_baseline
% git submodule update --init --recursive

(2) modify the code and edit tests/rt.conf to have tests you want and use rt.sh -l rt.conf to submit the job

