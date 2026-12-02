#!/bin/bash
DIR="$HOME/.local/share/snippets"

n=$(zenity --entry --title="Snippet picker" --text="Enter snippet number:") || exit
n=$(echo "$n" | xargs)
f="$DIR/$n.txt"

if [ ! -f "$f" ]; then
    zenity --warning --text="No snippet $n.txt found"
    exit
fi

wl-copy < "$f"
notify-send "Snippet $n copied"
