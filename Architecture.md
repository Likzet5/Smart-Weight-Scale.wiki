# Data flows
Loadcell/Strain gauge -> ADC -> MCU -> Bluetooth/Wifi -> App or Website hosted on MCU. 

ADC/MCU reads values from the loadcell with at least 100 SPS(to be revised). Don't know yet if some filtering shall be done on the MCU. Current implementation on the RPie solution is looking on 3 values and will sort the current value out if the diff is to great to be possible. **Research needs to be done to find what the max RFD(Rate of force development) people have and leave in some more room. ** Filtering of unlikely values could be done on the MCU and then average filtering could be done on the receiver end unless the means high amount of data and powerdraw compare to doing the filtering on the MCU.
Reason for MCU filtering: 
* Sends less data to the receiver - Potentially less power draw?
* Less compute on the app/website


Reason for receiver filtering:
* Makes updates easier if there needs to be any adjustments to the filtering. As its only to the app and not to the MCU. (Though if the MCU is hosting the webserver and website it still needs to be updated...)
* 