# Minimum path width - no paths narrower than this
16 blocks should be the size that would look right visually, although the player can walk on 1-unit length paths

# Half cover height - player can shoot over this
40 seems to be the limit for shooting over. 32 is a more accurate number to work with though since it seems to line up with the player's head

# Full cover height - fully blocks player
44 units will fully protect a player without jumping

# Easy jump height - easy jumps up will be this height.
30ish units is an easy hurdle. 16 units and the player will just walk up it like a staircase

# Max jump height - harder jumps up will be this height.
40 units seems to be the max

# Rocket jump height - jumps that require rocket jumping will be this height
144 is a "good" median height for this. 208 seems to be possible for rocket jumping, although that needs to be very precise. So maybe 200 would better serve a max height.

# Easy jump length - easy jumpable gaps will be this long.
128 units is a pretty simple gap without elevation and autorunning

# Hard jump length - harder jumpable gaps will be this long.
232 might end up being the max length a player can reach. So maybe use this number sparingly and go slightly lower for "general" hard gaps; something like 208-224.