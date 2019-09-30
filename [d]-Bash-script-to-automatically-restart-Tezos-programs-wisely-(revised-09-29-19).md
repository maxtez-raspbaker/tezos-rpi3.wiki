
More info about the purpose of this section can be found in [page [b] point F-26)](https://github.com/maxtez-raspbaker/tezos-rpi3/wiki/%5Bb%5D-Notes-to-setup-a-RPI3-with-Fedora-OS-%28aarch64-armv8%29-to-run-Tezos-starting-from-the-plain-OS-%28revised-09-02-19%29).\
A different _crontab_ instruction should be used, replace this:

_0 1 */2 * * /home/<[]()user[]()>/tz-restart.sh_

with 

_0 1 */2 * * /home/<[]()user[]()>/restart.sh_

***

The bash file _restart.sh_ should include the following lines:

_#! /bin/bash_\
_D=$(ls /tmp/.X11-unix |tr 'X' ':')_\
_DISPLAY=$D xterm -geometry 120x40+930+0 -e bash -c "/home/<[]()user[]()>/tz-restart.sh"&_

***

The improved _tz-restart.sh_ file is this:

_################################################################_\
_#! /bin/bash_

_# REPLACE port number,  <[]()user[]()> and <[]()address_baking_account[]()> WHERE NEEDED_

_# BEFORE THE RESTART OPERATION_\
_# read the existing list of endorsing/baking blocks in the file "tz-blocks" then trim old blocks_\
_# and then if needed update the list_\
_# by poking the network for endorsement and baking slots at new cycles_\
_# and finally_\
_# adjust the sleep time based on the vicinity of endorsing and baking operations_

_# pause_\
_sleep_time=10_

_################################################################_\
_# this is the file where the endorsement and baking block numbers are stored_\
_blocks_file="tz-blocks"_

_# read the block numbers_\
_i=1_\
_while IFS=" " read -r block[$i] cycle[$i]_\
_do_\
_cyclen[$i]=${cycle[$i]##*-}_\
_echo "block " $i ${block[$i]} ${cyclen[$i]}_\
_i=$((i+1))_\
_done < "$blocks_file"_

_# adjust the counter (no extra space at the end of the file tz-blocks)_\
_i=$((i-1))_\
_imax=$i_\
_cyclemax=${cyclen[$imax]}_\
_################################################################_

_current_cycle=$(TEZOS_CLIENT_UNSAFE_DISABLE_DISCLAIMER=y /home/<[]()user[]()>/tezos/tezos-client -port 8733 rpc get /chains/main/blocks/head/helpers/current_level | grep "level_position" | awk -F'[, ]' '{print $9}')_\
_echo "current cycle" $current_cycle_

_######################################################################_\
_# trim old blocks before the current cycle_\
_rm tz-blocks_

_for j in \`seq 1 $i\`;_\
_do_\
 _if [ ${cyclen[$j]} -ge $current_cycle ]_\
 _then_\
 _echo ${block[$j]} ${cycle[$j]} >> tz-blocks_\
 _fi_\
_done_

_######################################################################_\
_# check if some cycles are missing from the file list_\
_if [ $cyclemax -lt $(($current_cycle + 5)) ]_\
_then_\

_# how many new cycles need to be added to the file list_\
_n_new_cycles=\`expr $current_cycle + 5 - $cyclemax \`_

_################################################################_\
_# loop for 2 accounts_\
_acct[1]="tz1RGNGDdZtZU2ku2nWSUwFzDiWookarfiX2"_\
_acct[2]="xxxx"_

_# actually no, just one account_\
_for nacct in {1..1}_\
_do_

_acct=${acct[$nacct]}_

_######################################################################_\
_# big loop to add endorsements and baking from new cylcles_\
_for j in \`seq 1 $n_new_cycles\`;_\
_do_\
_new_cycle=\`expr $cyclemax + $j \`_\
_echo "#"$j "new cycle" $new_cycle "acct" $acct_

_######################################################################_\
_# POKE FOR NEW ENDORSEMENTS_\
_######################################################################_\
_# TEZOS_CLIENT_UNSAFE_DISABLE_DISCLAIMER=y_\
_/home/<[]()user[]()>/tezos/tezos-client -port 8733 rpc get /chains/main/blocks/head/helpers/endorsing_rights?"cycle=$new_cycle&delegate=$acct" > dummy_

_k=1_\
_while IFS= read -r line[$k]_\
_do_\
_#  echo ${line[$k]}_

_if [ $k -eq 1 ]_\
_then_\
_# echo ${line[$k]} | grep level |awk -F'[, ]' '{print $4}'_\
_nblock=$(echo ${line[$k]} | grep level |awk -F'[, ]' '{print $4}')_\
_else_\
_# echo ${line[$k]} | grep level |awk -F'[, ]' '{print $3}'_\
_nblock=$(echo ${line[$k]} | grep level |awk -F'[, ]' '{print $3}')_\
_fi_

_if [ $nblock ]_\
_then_\
_echo $nblock "E-"$new_cycle_\
_echo $nblock "E-"$new_cycle >> tz-blocks_\
_fi_

_k=$((k+1))_\
_done < "dummy"_\
_rm dummy_

_######################################################################_\
_# POKE FOR NEW BAKING_\
_######################################################################_\
_# TEZOS_CLIENT_UNSAFE_DISABLE_DISCLAIMER=y_\
_/home/<[]()user[]()>/tezos/tezos-client -port 8733 rpc get /chains/main/blocks/head/helpers/baking_rights?"cycle=$new_cycle&delegate=$acct&max_priority=4" > dummy_\
_k=1_\
_while IFS= read -r line[$k]_\
_do_\
_#  echo ${line[$k]}_

_if [ $((k%2)) -ne 0 ]_\
_then_\
_# odd lines_\
_# echo "odd" $k_

_if [ $k -eq 1 ]_\
_then_\
_# echo ${line[$k]} | grep level |awk -F'[, ]' '{print $4}'_\
_nblock=$(echo ${line[$k]} | grep level |awk -F'[, ]' '{print $4}')_\
_else_\
_# echo ${line[$k]} | grep level |awk -F'[, ]' '{print $3}'_\
_nblock=$(echo ${line[$k]} | grep level |awk -F'[, ]' '{print $3}')_\
_fi_

_else_\
_# even lines_\
_# echo "even" $k_

_prio=$(echo ${line[$k]} | grep priority |awk -F'[, ]' '{print $2}')_\
_echo $nblock "B"$prio"-"$new_cycle_\
_echo $nblock "B"$prio"-"$new_cycle >> tz-blocks_\
_fi_

_k=$((k+1))_\
_done < "dummy"_\
_rm dummy_

_######################################################################_\
_# end of the loop for the missing cycles_\
_done_

_# end of the loop for the 2 accounts_\
_done_

_fi_\
_######################################################################_

_# pause_\
_sleep_time=10_\
_################################################################_\
_# read current block from rpc command_\
_current_block=$(/home/max/tezos/tezos-client -port 8735 rpc get /chains/main/blocks/head/helpers/current_level? | grep level |awk -F'[, ]' '{print $3}')_

_# read current block from file (for testing purposes)_\
_# current_block=$(cat tz-current-block | grep level |awk -F'[, ]' '{print $3}')_

_echo "current block " $current_block_

_################################################################_\
_# this is the file where the endorsement and baking block numbers are stored_\
_blocks_file="tz-blocks"_

_##### first sort it out ####_\
_cp "$blocks_file" dummy_\
_sort -n dummy > "$blocks_file"_\
_rm dummy_

_# read the block numbers_\
_i=1_\
_while IFS=" " read -r block[$i] cycle_\
_do_\
  _echo "block " $i ${block[$i]} $cycle_\
_i=$((i+1))_\
_done < "$blocks_file"_

_# adjust the counter (no extra space at the end of the file tz-blocks)_\
_i=$((i-1))_\
_imax=$i_\
_cyclemax=${cyclen[$imax]}_\
_#########################################################################################_\
_# need to find in the list the first block that is equal or greater than the current block_\
_first_p=$imax_\
_for j in \`seq 1 $imax\`;_\
_do_

_if [ ${block[$j]} -ge $current_block ]_\
_then_\
 _if [ ${block[$j]} -lt ${block[$first_p]} ]_\
 _then_\
 _first_p=$j_\
 _fi_\
_fi_

_done_

_if [ $first_p -eq $imax ]_\
_then_\
_echo "hoho we have a problem, all the blocks in the list are older than the current block"_\
_echo "set this block as the last, and restart right away (fingers crossed)"_\
_fi_

_echo "first future block next to the current block" $current_block "is #"$first_p ${block[$first_p]}_

_##########################################################################################_\
_# if the first incoming block is at least 15 blocks away from the current block, then restart now_\
_# alternatively check if the difference between the slowest appearance of a block_\
_# and the fastest appearance of the next block is big enough to allow for a restart_\
_# fastest progress -> 1 block every minute_\
_# slowest progress -> start with 1 block every 2 minutes(20/10) then 18/10,16/10...10/10_\
_# conservative restart time set to 15 blocks_

_if [ $((current_block +15)) -lt ${block[$first_p]} ]_\
_then_\
_sleep_time=$sleep_time_\
_echo "got it! restart right away" $first_p ${block[$first_p]} $sleep_time"sec"_

_elif [ $first_p -eq $imax ]_\
_then_\
_sleep_time=$sleep_time_\
_echo "not good! all blocks older than the current but restart right away" $imax ${block[$imax]} $sleep_time"sec"_

_elif [ $((current_block +15)) -gt ${block[$imax]} ]_\
_then_\
_sleep_time=\`expr $sleep_time + 60 \* 2 \* \( ${block[$imax]} - $current_block \) \`_\
_echo "not good! current block + 15 is greater than the last block in the list, restart after it" $imax ${block[$imax]} $sleep_time"sec"_\

_else_

_### the first incoming block is too close to the current, search for another one_\
_for scale in \`seq 20 -2 10\`;_\
_do_\
_echo "scale" $scale"/10"_

_for j in \`seq $((first_p+1)) $((imax-1))\`;_\
_do_

_blockj=${block[$j]}_\
_jp=$((j+1))_\
_blockjp=${block[$jp]}_

 _if [ \`expr $blockj \+ 15\` -lt $blockjp ] && [ \`expr $current_block \+ 15 \+ $scale \* \( $blockj - $current_block \) \/ 10\` -lt $blockjp ]_\
 _then_\
 _echo $blockjp_\
 _echo \`expr $blockj \+ 15\` \`expr $current_block \+ 15 \+ $scale \* \( $blockj - $current_block \) \/ 10\` "scale" $scale_\
 _sleep_time=\`expr $sleep_time \+ 60 \* $scale \* \( $blockj - $current_block \) \/ 10 \`_\
 _echo "got it! restart later" $j $blockj \`expr \( $blockj - $current_block \)\` $sleep_time"sec"_\
 _break 2_\
 _fi_

_done_\
_done_

 _if [ $j -eq $((imax-1)) ] && [ $scale -eq 10 ]_\
 _then_\
 _echo "ohoh we have a problem, no time windows available for restart, start now"_\
_# exit_\
 _sleep_time=$sleep_time_\
 _fi_

_fi_

_##########################################################################_\
_# set the sleep time before starting the stop/start operations_

_sleep $sleep_time_

_#############################################################################_\
_# tz-stop_

_sleep 10_\
_kill -2 $(pgrep -f tezos-baker-004-Pt24m4xi)_\
_sleep 10_\
_kill -2 $(pgrep -f tezos-endorser-004-Pt24m4xi)_\
_sleep 20_\
_kill -2 $(pgrep -f tezos-node)_\
_sleep 60_\
_sync ; echo 3 | sudo tee -a /proc/sys/vm/drop_caches_

_##############################################################################_\
_# the following start commands should be adjusted according to the owner setup_\
_# (for example below it is assumed an X11 desktop, rpc port 8733 and local tezos signer via port 9793/tcp)_\
_# tz-start_

_D=$(ls /tmp/.X11-unix |tr 'X' ':')_

_sleep 20_\
_DISPLAY=$D xterm -geometry 178x40+902+450 -hold -e bash -c "/home/<[]()user[]()>/tezos/tezos-node run"&_\
_sleep 120_

_DISPLAY=$D xterm -geometry 120x40+0+0 -hold -e bash -c "/home/<[]()user[]()>/tezos/tezos-baker-004-Pt24m4xi -port 8733 -R tcp://localhost:9793/<address_baking_account> run with local node /media/hd/.tezos-node <[]()alias_baking_account[]()>"&_\
_sleep 30_\
_DISPLAY=$D xterm -geometry 120x40+0+470 -hold -e bash -c "/home/<[]()user[]()>/tezos/tezos-endorser-004-Pt24m4xi -port 8733 -R tcp://localhost:9793/<address_baking_account> run <[]()alias_baking_account[]()>"&_\
_sleep 10_

_################################################################_

(NOTE: if the remote-signer is located on a different machine, replace _tcp://localhost:9793_ with the IP address of the remote-signer machine, for example _tcp://192.168.0.1:9793_)