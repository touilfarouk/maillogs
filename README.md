#!/bin/bash
# chmod +x bnrep.sh
# Run: bash mail_summary_bydate.sh
# Save cp /root/mail_summary_bydate.txt /home/bneder

OUTFILE="$HOME/mail_summary_bydate.txt"
TMPFILE=$(mktemp)

# Current year
CURRENT_YEAR=$(date +%Y)

# 1️⃣ Read current mail.log first
if [[ -f /var/log/mail.log ]]; then
    cat /var/log/mail.log >> "$TMPFILE"
fi

# 2️⃣ Read rotated logs (mail.log.1, mail.log.2.gz, etc.)
for f in /var/log/mail.log.*; do
    [[ -e "$f" ]] || continue
    if [[ $f == *.gz ]]; then
        zcat "$f" >> "$TMPFILE"
    else
        cat "$f" >> "$TMPFILE"
    fi
done

# Parse logs and include full datetime for sorting
# Parse logs and include full datetime for sorting
awk -v year="$CURRENT_YEAR" '
/ from=</ {
    id=$6
    recv_date[id]=$1" "$2" "$3" "year
    # Convert month to number for sorting
    month_num["Jan"]="01"; month_num["Feb"]="02"; month_num["Mar"]="03"; month_num["Apr"]="04"
    month_num["May"]="05"; month_num["Jun"]="06"; month_num["Jul"]="07"; month_num["Aug"]="08"
    month_num["Sep"]="09"; month_num["Oct"]="10"; month_num["Nov"]="11"; month_num["Dec"]="12"
    split($3,time_parts,":")
    recv_timestamp[id]=year "-" month_num[$1] "-" $2 " " $3
    match($0,/from=<[^>]+/)
    sender[id]=substr($0,RSTART+6,RLENGTH-6)
    match($0,/size=[0-9]+/)
    if(RSTART) size[id]=substr($0,RSTART+5,RLENGTH-5)
}

/ to=</ {
    id=$6
    send_date=id"_"NR
    sent[send_date]=$1" "$2" "$3" "year
    match($0,/to=<[^>]+/)
    receiver=substr($0,RSTART+3,RLENGTH-3)
    match($0,/status=[^ ]+/)
    status=substr($0,RSTART+7,RLENGTH-7)
    print recv_timestamp[id], id, \
          "| RECEPTION:", recv_date[id], \
          "| SENT:", sent[send_date], \
          "| FROM:", sender[id], \
          "| TO:", receiver, \
          "| SIZE:", size[id], \
          "| STATUS:", status
}' "$TMPFILE" | sort -r | cut -d' ' -f2- > "$OUTFILE"


# Clean up
rm -f "$TMPFILE"

echo "✅ All mails extracted (mail.log first, then rotated logs) and sorted by reception date to $OUTFILE"
