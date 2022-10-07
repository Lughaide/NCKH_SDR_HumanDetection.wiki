# [Installation](https://github.com/Lughaide/NCKH_SDR_HumanDetection/wiki/1.-Installation)
A short installation guide to quickly install GNU Radio into a fixed folder.
# Hardware setup & check
Pybombs should already installed the necessary drivers for the USRP, namely the UHD.<br>
On command line (bash), run ``uhd_config_info --version`` to reconfirm the installation of UHD.<br>
# GNU Radio flowgraph
The OFDM flowgraphs are **slightly modified** from GNU Radio gr-digital OFDM examples: [OFDM examples](https://github.com/gnuradio/gnuradio/tree/main/gr-digital/examples/ofdm)<br>
- Tx graph: 0 changes, only added several GUI blocks for changing runtime variables.
- Rx graph: Added a small Python block/[script](https://github.com/Lughaide/NCKH_SDR_HumanDetection/blob/main/hier_blocks/csi_extractor_script.py) for a single subcarrier CSI visualization.
