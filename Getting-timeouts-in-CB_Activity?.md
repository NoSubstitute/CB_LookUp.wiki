## When you have many devices, you will eventually run into timeouts.
The script simply can't run through all devices before it crashes. It's simple, really. Every time you introduce a column, you also introduce another 32000 (or how many devices you have) cells of data.

### However, there is a completely separate solution.
I use this for other purposes. Of course I mean using GAMADV-XTD3. :-)

Here's how you can upload fresh device data into the same sheet again and again.

The gam command below will upload devices to the sheet called **Devices**, filter only those that are _active_ and are tagged as _Chromebox_ models.

`gam config csv_output_row_filter "'^model$:regex:Chromebox','^status$:regex:active'" redirect csv - multiprocess todrive tdfileid FileIDOfTheCB_ActivitySheet tdtitle "CB_Activity" tdsheet Devices tdupdatesheet true print cros fields serialNumber,ou,lastSync,model,recentusers,status listlimit 1`

These are just my filters, no need to have them, but _Deprovisioned_ devices, for example, aren't that relevant for [CB_LookUp](https://github.com/NoSubstitute/CB_LookUp).

If you only want to skip deprovisioned devices you could instead use a _drop filter_ only.

`config csv_output_row_drop_filter "'^status$:regex:deprovisioned'"`

Do note that the headers of the columns are different, and also in another order in my GAM example. You can adjust the order, but you can't decide the headers, as they are pulled straight from the API. You may have to adjust column references in [CB_LookUp](https://github.com/NoSubstitute/CB_LookUp) to match these new columns.

Then you just schedule that to run as often as you like. No script time limits and rarely any crashes.