# [Installation](https://github.com/Lughaide/NCKH_SDR_HumanDetection/wiki/1.-Installation)
Use [Pybombs](https://github.com/gnuradio/pybombs) for simplified installation of GNU Radio:
## Pybombs installation
1. Install Pybombs using package manager<br>
- For Ubuntu:
```
sudo apt-get install python3-pip  
sudo pip3 install pybombs
```
- Use corresponding package manager for other OS-es<br>
```
#TBA
```
2. Install Pybombs from source
- Clone the source code GitHub repository:
```
cd ~/
git clone https://github.com/gnuradio/pybombs.git
cd ~/pybombs
```
- Build in user directory:
```
python setup.py build
```
(or install in system directory for system-wide usage)
```
sudo python setup.py install
```
## Install GNU Radio & necessary dependencies
- Apply default config & recipes
```
pybombs auto-config
pybombs recipes add-defaults
```
- Install GNU Radio
```
pybombs prefix init ~/{base_folder} -R {your_recipe}
```
where `~/{base_folder}` is the installation directory and `{your_recipe}` is the recipe for GNU Radio installation.
Quoted from Pybombs's guide (as of November 10th, 2022):
>Recipes
>
>There are several gnuradio recipes for use with the pybombs prefix command:
>
>>    `gnuradio38` builds GNU Radio 3.8 from the `maint-3.8` branch<br>
>>    `gnuradio39` builds GNU Radio 3.9 from the `maint-3.9` branch<br>
>>    `gnuradio310` builds GNU Radio 3.10 from the `maint-3.10` branch<br>
>>    `gnuradio-default` builds the latest maintenance branch (currently `maint-3.10`)<br>
>>    `gnuradio-main` builds GNU Radio's main branch<br>
>
>In the following instructions, the notation {your_recipe} denotes your choice of recipe.<br>

Example: The following command will install GNU Radio 3.10 to your home directory, in a folder named `gr3.10`.
```
pybombs prefix init ~/gr3.10 -R gnuradio310
```
# Hardware setup & check

# GNU Radio flowgraph
Main graph
Hier block
