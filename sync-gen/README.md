# Video Sync Generator

This is a Eurorack-format SD video sync generator derived from the **LZX Cadet Sync Generator**, with a few modifications.

There are two PCB versions included:
- `PCB/` with **rear BNC**  
- `PCB_RCA/` with **rear RCA**

The front panel gerbers are in `PCB_Panel/`

## Differences from the original Cadet design
- **External Sync LED**  
  A front-panel LED indicates when external sync is present.
- **VCXO replacement**  
  The original VCXO has been replaced with a more easily sourced alternative.  
  > If you have trouble sourcing the VCXO, Taobao reshippers such as [superbuy.com](https://www.superbuy.com) can be used.  
  > VCXO link: [Taobao product page](https://m.tb.cn/h.gXka5IRwx9xheze?tk=qKCwWulmoJ0)
- **BNC connectors (front)**  
  Uses BNC connectors on the front panel instead of RCA.
- **Lower BNC output**  
  The lower front-panel BNC is not a loop-through of the input, but a direct output of the sync signal.
- **Standard selection (PAL/NTSC)**  
  The front switch has been omitted. Instead, a jumper on the PCB selects the standard.
- **Cat**
  The PCB now features greatly improved feline properties


## Credits

This project is a derivative of the **LZX Cadet Sync Generator**, originally designed and released as open hardware by awesome people at [LZX Industries](https://github.com/lzxindustries/lzxcadet).  
All credit for the original design goes to LZX Industries.