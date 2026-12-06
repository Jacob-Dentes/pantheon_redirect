# pantheon_redirect

`identity.txt` names the Pantheon server that is running now: its Steam identity, the build it
runs, and a signature under the certificate that server presents.

It is an address, not a permission. Anyone who can serve this file can send a client somewhere,
and that is all they can do — the client checks the signature against a root compiled into it,
and then checks the certificate of whatever answers. A rewritten file costs a player a failed
connection attempt; it cannot put them on a server the root did not certify.

`scripts/deploy.sh` in the Pantheon repository writes this file. During a rollover it holds two
entries, the new server first and the one draining second, so every moment of a deploy names a
server that is accepting.
