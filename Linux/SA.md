
---
## Shell info and active flags

```bash
printf '%s\n' "$BASH_VERSION" "$0" "$-"
```

| Flag | Name        | Turn on                       | Turn off | Meaning                                                                                                       |
| :--: | ----------- | ----------------------------- | -------- | ------------------------------------------------------------------------------------------------------------- |
| `a`  | allexport   | `set -a`                      | `set +a` | Export every variable and function you create or change                                                       |
| `b`  | notify      | `set -b`                      | `set +b` | Report finished background jobs immediately, not at the next prompt                                           |
| `c`  | (status)    | `bash -c '…'`                 | —        | Commands came from a `-c` string                                                                              |
| `e`  | errexit     | `set -e`                      | `set +e` | Exit as soon as any command fails                                                                             |
| `f`  | noglob      | `set -f`                      | `set +f` | Don't expand wildcards (`*`, `?`, `[...]`)                                                                    |
| `h`  | hashall     | `set -h`                      | `set +h` | Remember where commands live in `PATH`                                                                        |
| `i`  | (status)    | interactive start / `bash -i` | —        | Interactive shell                                                                                             |
| `k`  | keyword     | `set -k`                      | `set +k` | `VAR=value` anywhere on a command line goes into the command's environment                                    |
| `m`  | monitor     | `set -m`                      | `set +m` | Job control: Ctrl-Z, `fg`, `bg`, job status messages                                                          |
| `n`  | noexec      | `set -n`                      | `set +n` | Read commands without running them (syntax check; ignored at a prompt)                                        |
| `p`  | privileged  | `set -p`                      | `set +p` | Ignore `ENV`/`BASH_ENV` and functions from the environment; automatic when real and effective user IDs differ |
| `r`  | (status)    | `bash -r` / `rbash`           | —        | Restricted shell                                                                                              |
| `s`  | (status)    | `bash -s` / interactive start | —        | Commands read from standard input                                                                             |
| `t`  | onecmd      | `set -t`                      | `set +t` | Exit after reading and running one command                                                                    |
| `u`  | nounset     | `set -u`                      | `set +u` | Treat an unset variable as an error                                                                           |
| `v`  | verbose     | `set -v`                      | `set +v` | Print each input line as it's read                                                                            |
| `x`  | xtrace      | `set -x`                      | `set +x` | Print each command, after expansion, before running it                                                        |
| `B`  | braceexpand | `set -B`                      | `set +B` | Brace expansion: `{a,b}`, `{1..5}`                                                                            |
| `C`  | noclobber   | `set -C`                      | `set +C` | `>` won't overwrite an existing file                                                                          |
| `E`  | errtrace    | `set -E`                      | `set +E` | Functions, command substitutions and subshells inherit the `ERR` trap                                         |
| `H`  | histexpand  | `set -H`                      | `set +H` | History expansion: `!!`, `!$`, `!foo`                                                                         |
| `P`  | physical    | `set -P`                      | `set +P` | `cd` and `pwd` resolve symlinks to the real path                                                              |
| `T`  | functrace   | `set -T`                      | `set +T` | Functions and subshells inherit the `DEBUG` and `RETURN` traps                                                |


---

## Who am I, really

#### 1a. Identity and groups (standard user) (zsh/bash)

**Reads** `/etc/passwd`, `/etc/group`, `/proc/self/status`

| Group            | Why it matters                                       |
| ---------------- | ---------------------------------------------------- |
| `sudo` / `wheel` | may run commands as root                             |
| `docker` / `lxd` | can mount the host filesystem via a container → root |
| `disk`           | raw read of the block devices                        |
| `shadow`         | read password hashes                                 |
| `adm`            | read most logs (incl. journal)                       |


```bash
(set +euf; IFS=$' \t\n'; unset U G; declare -A U=() G=(); l= gid=; while IFS=: read -r n _ u _; do [[ -n $u && -z ${U[$u]} ]] && U[$u]=$n; done </etc/passwd; while IFS=: read -r n _ g _; do [[ -n $g && -z ${G[$g]} ]] && G[$g]=$n; done </etc/group; while IFS=$'\t' read -r k _ e _; do [[ $k == Gid: ]] && { gid=$e; break; }; done </proc/self/status; for g in "${GROUPS[@]}"; do l+="${l:+,}$g${G[$g]:+(${G[$g]})}"; done; echo "${U[$EUID]:-$EUID}"; echo "uid=$UID${U[$UID]:+(${U[$UID]})} gid=$gid${G[$gid]:+(${G[$gid]})} groups=$l") 2>/dev/null
```

**Interpret**

- First line is the effective username (what `whoami` prints).
- `uid=` real user; `euid=` is shown only if it differs (running set-uid, or after a partial privilege drop).
- `groups=` is your access map.

#### 1b. Who actually holds this shell (root detail)


```bash
(set +euf; IFS=$' \t\n'; unset U C; declare -A U=(); while IFS=: read -r n _ u _; do [[ -n $u && -z ${U[$u]} ]] && U[$u]=$n; done </etc/passwd; echo "${U[$EUID]:-$EUID}"; ((EUID)) && echo "  [!] effective uid is $EUID, not 0"; lu=; read -r lu </proc/self/loginuid; [[ -z $lu || $lu == 4294967295 ]] && echo "  login user : unset (no PAM login session: service, cron or container)" || echo "  login user : ${U[$lu]:-?} (uid $lu)"; [[ -n $SUDO_USER ]] && echo "  sudo from  : $SUDO_USER (uid ${SUDO_UID:-?})"; i= o= c=; read -r i o c </proc/self/uid_map; if [[ "$i $o $c" == "0 0 4294967295" ]]; then echo "  namespace  : initial user namespace (real host identity)"; elif [[ -n $c ]]; then echo "  namespace  : user namespace; uid $EUID here is uid $((o+EUID-i)) on the host"; fi; e=0 b=0 s=? p=?; while IFS=$'\t' read -r k v; do case $k in CapEff:) e=$((16#$v));; CapBnd:) b=$((16#$v));; Seccomp:) s=$v;; NoNewPrivs:) p=$v;; esac; done </proc/self/status; L=40; read -r L </proc/sys/kernel/cap_last_cap; F=$(( (1<<(L+1))-1 )); C=(chown dac_override dac_read_search fowner fsetid kill setgid setuid setpcap linux_immutable net_bind_service net_broadcast net_admin net_raw ipc_lock ipc_owner sys_module sys_rawio sys_chroot sys_ptrace sys_pacct sys_admin sys_boot sys_nice sys_resource sys_time sys_tty_config mknod lease audit_write audit_control setfcap mac_override mac_admin syslog wake_alarm block_suspend audit_read perfmon bpf checkpoint_restore); h=0 H= M=; for ((x=0;x<=L;x++)); do if ((e>>x&1)); then ((++h)); H+=" ${C[x]:-cap_$x}"; else M+=" ${C[x]:-cap_$x}"; fi; done; if ((e==F)); then echo "  caps       : all $((L+1)) capabilities"; elif ((e==0)); then ((EUID)) && echo "  caps       : none" || echo "  caps       : none - uid 0 in name only"; elif ((h>=L+1-h)); then echo "  caps       : $h of $((L+1)); missing:$M"; else echo "  caps       : $h of $((L+1)); held:$H"; fi; ((b==F)) || echo "  bounding   : reduced, typical of a container"; case $s in 0) s=off;; 1) s=strict;; 2) s=filter;; esac; echo "  confinement: seccomp=$s no_new_privs=$p") 2>/dev/null
```

**Reads** `/proc/self/loginuid`, `/proc/self/uid_map`, `/proc/self/status` (`CapEff`/`CapBnd`/`Seccomp`/`NoNewPrivs`), `/proc/sys/kernel/cap_last_cap`

**Interpret**

- **login user** — the original human. `loginuid` survives `su`/`sudo`, so `root` with `login user : alice (uid 30033)` means alice escalated. **`unset`** means no PAM login: a service, cron job, or container process — _not_ an interactive operator.
- **namespace** — `initial user namespace (real host identity)` is true host root. `user namespace; uid 0 here is uid N on the host` means this "root" is unprivileged on the host (rootless container / `unshare -r`); its power stops at the namespace boundary.
- **caps** — effective capabilities. `all 41` is unconfined root; a partial list is the real power regardless of the name "root"; `none` = uid 0 in name only.
- **bounding** — `reduced` caps a ceiling on what can ever be gained; the signature of a container.
- **confinement** — `seccomp=filter` means syscalls are filtered; `no_new_privs=1` blocks gaining privileges through exec (set-uid binaries won't help).

**Flags** — a real person named in `login user` on a root shell = an escalation happened; `namespace: user namespace` = your "root" is weaker than it looks; `seccomp=filter` / `no_new_privs=1` = a sandbox.




## OS Host/Kernel/Distro

```bash
while IFS= read -r l || [[ -n $l ]]; do printf '%s\n' "$l"; done < /proc/version
while IFS= read -r l || [[ -n $l ]]; do printf '%s\n' "$l"; done < /etc/os-release
while IFS= read -r l || [[ -n $l ]]; do printf '%s\n' "$l"; done < /proc/cmdline
```



## IP configuration

3a. This namespace (standard user)

**Reads** `/proc/self/net/{dev,route,fib_trie,if_inet6,ipv6_route}`, `/sys/class/net/*`, `/etc/resolv.conf`

```bash
(set +euf; IFS=$' \t\n'; Z=00000000000000000000000000000000; _hx(){ REPLY=$(( (16#${1:6:2}<<24)|(16#${1:4:2}<<16)|(16#${1:2:2}<<8)|16#${1:0:2} )); }; _dq(){ REPLY=$(($1>>24&255)).$(($1>>16&255)).$(($1>>8&255)).$(($1&255)); }; _f6(){ local -a g=(); local x i s=-1 b=-1 n=0; for x; do printf -v x %x $((16#$x)); g+=($x); done; if [[ "${g[*]:0:6}" == "0 0 0 0 0 ffff" ]]; then REPLY=::ffff:$((16#${g[6]}>>8)).$((16#${g[6]}&255)).$((16#${g[7]}>>8)).$((16#${g[7]}&255)); return; fi; for ((i=0;i<8;i++)); do if [[ ${g[i]} == 0 ]]; then ((s<0)) && s=$i; ((i-s+1>n)) && { b=$s; n=$((i-s+1)); }; else s=-1; fi; done; local IFS=:; ((n<2)) && REPLY="${g[*]}" || REPLY="${g[*]:0:b}::${g[*]:b+n}"; }; _show(){ local N=$1 Y=$2 R=$3 l n e i x p m la s t de gw fl ma dv; local -a f=() I=() RD=() RM=() RV=() GW=(); local -A V4=() V6=() RX=() TX=() Q=(); { read -r; read -r; while read -r l; do n=${l%%:*}; n=${n##* }; f=(${l#*:}); I+=("$n"); RX[$n]="${f[0]} bytes, ${f[1]} packets"; TX[$n]="${f[8]} bytes, ${f[9]} packets"; done; } <$N/dev; { read -r; while read -r x de gw fl _ _ _ ma _; do [[ -n $ma ]] || continue; if [[ $de$ma == 0000000000000000 ]]; then _hx $gw; _dq $REPLY; GW+=("$REPLY dev $x"); elif (( (16#$fl & 2) == 0 )); then _hx $de; RD+=($REPLY); _hx $ma; RM+=($REPLY); RV+=($x); fi; done; } <$N/route; while read -r l; do case $l in '|-- '*) la=${l#'|-- '};; '/32 host LOCAL'*) [[ -z $la || -n ${Q[$la]} ]] && continue; Q[$la]=1; f=(${la//./ }); x=$(( (f[0]<<24)|(f[1]<<16)|(f[2]<<8)|f[3] )); dv=-; p=32; m=-1; for i in "${!RV[@]}"; do (( (x&RM[i])==RD[i] && RM[i]>m )) && { m=${RM[i]}; dv=${RV[i]}; }; done; if ((m>=0)); then p=0; while ((m)); do ((p+=m&1, m>>=1)); done; elif [[ $la == 127.* ]]; then dv=lo; p=8; fi; V4[$dv]+="$la/$p ";; esac; done <$N/fib_trie; while read -r l _ p s _ dv; do [[ -n $dv ]] || continue; _f6 ${l:0:4} ${l:4:4} ${l:8:4} ${l:12:4} ${l:16:4} ${l:20:4} ${l:24:4} ${l:28:4}; case $s in 00) s=global;; 10) s=host;; 20) s=link;; 40) s=site;; esac; V6[$dv]+="$REPLY/$((16#$p))|$s "; done <$N/if_inet6; while read -r l p _ _ x _ _ _ _ dv; do [[ $l == "$Z" && $p == 00 && -n $x && $x != "$Z" ]] || continue; _f6 ${x:0:4} ${x:4:4} ${x:8:4} ${x:12:4} ${x:16:4} ${x:20:4} ${x:24:4} ${x:28:4}; GW+=("$REPLY dev $dv"); done <$N/ipv6_route; for n in "${I[@]}"; do s= m= t=; if ((Y)); then read -r s </sys/class/net/$n/operstate; read -r m </sys/class/net/$n/address; read -r t </sys/class/net/$n/mtu; fi; echo "$n:${s:+ state ${s^^}}${t:+ mtu $t}${m:+ ether $m}"; for e in ${V4[$n]}; do echo "    inet  $e"; done; for e in ${V6[$n]}; do echo "    inet6 ${e%|*} scope ${e#*|}"; done; echo "    RX ${RX[$n]}"; echo "    TX ${TX[$n]}"; done; for e in ${V4[-]}; do echo "unplaced: inet $e (no on-link route)"; done; for e in "${GW[@]}"; do echo "default via $e"; done; while read -r x e _; do [[ $x == nameserver ]] && echo "dns $e"; done <$R; }; _show /proc/self/net 1 /etc/resolv.conf) 2>/dev/null
```

**Interpret**

- Per interface: `state` (UP/DOWN/UNKNOWN — `lo` is always UNKNOWN), `mtu`, `ether` (MAC), then each `inet`/`inet6` address with prefix length.
- `RX`/`TX` counters show whether an interface actually carries traffic — an address on a quiet interface may be unused.
- `default via` is the gateway and the interface that reaches it.
- `dns` lines are the resolvers.

**Flags** — an odd MTU (e.g. `1400`) often means an overlay/VPN/cloud fabric; multiple UP interfaces in different subnets = the host is **multi-homed**; a gateway/DNS in an interesting range hints at the surrounding network.

3b. Every namespace (root)

**Reads** the same files under `/proc/<pid>/net/...` for one representative PID per distinct network namespace, plus each namespace's own `/proc/<pid>/root/etc/resolv.conf`.

```bash
(set +euf; IFS=$' \t\n'; Z=00000000000000000000000000000000; _hx(){ REPLY=$(( (16#${1:6:2}<<24)|(16#${1:4:2}<<16)|(16#${1:2:2}<<8)|16#${1:0:2} )); }; _dq(){ REPLY=$(($1>>24&255)).$(($1>>16&255)).$(($1>>8&255)).$(($1&255)); }; _f6(){ local -a g=(); local x i s=-1 b=-1 n=0; for x; do printf -v x %x $((16#$x)); g+=($x); done; if [[ "${g[*]:0:6}" == "0 0 0 0 0 ffff" ]]; then REPLY=::ffff:$((16#${g[6]}>>8)).$((16#${g[6]}&255)).$((16#${g[7]}>>8)).$((16#${g[7]}&255)); return; fi; for ((i=0;i<8;i++)); do if [[ ${g[i]} == 0 ]]; then ((s<0)) && s=$i; ((i-s+1>n)) && { b=$s; n=$((i-s+1)); }; else s=-1; fi; done; local IFS=:; ((n<2)) && REPLY="${g[*]}" || REPLY="${g[*]:0:b}::${g[*]:b+n}"; }; _show(){ local N=$1 Y=$2 R=$3 l n e i x p m la s t de gw fl ma dv; local -a f=() I=() RD=() RM=() RV=() GW=(); local -A V4=() V6=() RX=() TX=() Q=(); { read -r; read -r; while read -r l; do n=${l%%:*}; n=${n##* }; f=(${l#*:}); I+=("$n"); RX[$n]="${f[0]} bytes, ${f[1]} packets"; TX[$n]="${f[8]} bytes, ${f[9]} packets"; done; } <$N/dev; { read -r; while read -r x de gw fl _ _ _ ma _; do [[ -n $ma ]] || continue; if [[ $de$ma == 0000000000000000 ]]; then _hx $gw; _dq $REPLY; GW+=("$REPLY dev $x"); elif (( (16#$fl & 2) == 0 )); then _hx $de; RD+=($REPLY); _hx $ma; RM+=($REPLY); RV+=($x); fi; done; } <$N/route; while read -r l; do case $l in '|-- '*) la=${l#'|-- '};; '/32 host LOCAL'*) [[ -z $la || -n ${Q[$la]} ]] && continue; Q[$la]=1; f=(${la//./ }); x=$(( (f[0]<<24)|(f[1]<<16)|(f[2]<<8)|f[3] )); dv=-; p=32; m=-1; for i in "${!RV[@]}"; do (( (x&RM[i])==RD[i] && RM[i]>m )) && { m=${RM[i]}; dv=${RV[i]}; }; done; if ((m>=0)); then p=0; while ((m)); do ((p+=m&1, m>>=1)); done; elif [[ $la == 127.* ]]; then dv=lo; p=8; fi; V4[$dv]+="$la/$p ";; esac; done <$N/fib_trie; while read -r l _ p s _ dv; do [[ -n $dv ]] || continue; _f6 ${l:0:4} ${l:4:4} ${l:8:4} ${l:12:4} ${l:16:4} ${l:20:4} ${l:24:4} ${l:28:4}; case $s in 00) s=global;; 10) s=host;; 20) s=link;; 40) s=site;; esac; V6[$dv]+="$REPLY/$((16#$p))|$s "; done <$N/if_inet6; while read -r l p _ _ x _ _ _ _ dv; do [[ $l == "$Z" && $p == 00 && -n $x && $x != "$Z" ]] || continue; _f6 ${x:0:4} ${x:4:4} ${x:8:4} ${x:12:4} ${x:16:4} ${x:20:4} ${x:24:4} ${x:28:4}; GW+=("$REPLY dev $dv"); done <$N/ipv6_route; for n in "${I[@]}"; do s= m= t=; if ((Y)); then read -r s </sys/class/net/$n/operstate; read -r m </sys/class/net/$n/address; read -r t </sys/class/net/$n/mtu; fi; echo "$n:${s:+ state ${s^^}}${t:+ mtu $t}${m:+ ether $m}"; for e in ${V4[$n]}; do echo "    inet  $e"; done; for e in ${V6[$n]}; do echo "    inet6 ${e%|*} scope ${e#*|}"; done; echo "    RX ${RX[$n]}"; echo "    TX ${TX[$n]}"; done; for e in ${V4[-]}; do echo "unplaced: inet $e (no on-link route)"; done; for e in "${GW[@]}"; do echo "default via $e"; done; while read -r x e _; do [[ $x == nameserver ]] && echo "dns $e"; done <$R; }; ((EUID)) && echo "[!] not root: namespaces of other users' processes are skipped"; unset R; R=(self); for p in /proc/[0-9]*; do [[ -e $p/ns/net ]] || continue; n=1; for r in "${R[@]}"; do [[ $p/ns/net -ef /proc/$r/ns/net ]] && { n=0; break; }; done; ((n)) && R+=(${p#/proc/}); done; for r in "${R[@]}"; do if [[ $r == self ]]; then echo "=== network namespace of this shell ==="; _show /proc/self/net 1 /etc/resolv.conf; else c=; read -r c </proc/$r/comm; echo; echo "=== network namespace of pid $r (${c//[[:cntrl:]]/?}) ==="; _show /proc/$r/net 0 /proc/$r/root/etc/resolv.conf; fi; done) 2>/dev/null
```


**Interpret** — output is grouped under `=== network namespace of pid N (comm) ===` headers. The first block is your own shell's namespace; extra blocks are **separate network stacks on the same host** — almost always containers.

**Flags** — each additional namespace is another host sharing the kernel; its addresses, gateways and DNS describe an internal network invisible to the standard-user command.


## Connections and listeners

Both commands take an optional `-l` to show **listening sockets only** (change `L=0` to `L=1` at the start of the line, already done in the `-l` snippets below).

### 4a. Standard user

**All sockets:**

```bash
(set +euf; IFS=$' \t\n'; L=0; unset U O S; declare -A U=() O=() S=([01]=ESTABLISHED [02]=SYN_SENT [03]=SYN_RECV [04]=FIN_WAIT1 [05]=FIN_WAIT2 [06]=TIME_WAIT [07]=CLOSE [08]=CLOSE_WAIT [09]=LAST_ACK [0A]=LISTEN [0B]=CLOSING [0C]=NEW_SYN_RECV); I=0; while IFS=$': \t' read -r k v; do [[ $k == ino ]] && I=1; done </proc/self/fdinfo/2; while IFS=: read -r n _ u _; do [[ -n $u && -z ${U[$u]} ]] && U[$u]=$n; done </etc/passwd; for p in /proc/[0-9]*; do [[ -O $p && -r $p/fd && -x $p/fd ]] || continue; c=; read -r c <$p/comm; c=${c//[[:cntrl:]]/?}; for x in $p/fdinfo/[0-9]*; do [[ -S $p/fd/${x##*/} ]] || continue; while IFS=$': \t' read -r k v; do [[ $k == ino ]] && { O[$v]+="${O[$v]:+,}${p#/proc/}/$c"; break; }; done <$x; done; done; _f6(){ local -a g=(); local x i s=-1 b=-1 n=0; for x; do printf -v x %x $((16#$x)); g+=($x); done; if [[ "${g[*]:0:6}" == "0 0 0 0 0 ffff" ]]; then REPLY=::ffff:$((16#${g[6]}>>8)).$((16#${g[6]}&255)).$((16#${g[7]}>>8)).$((16#${g[7]}&255)); return; fi; for ((i=0;i<8;i++)); do if [[ ${g[i]} == 0 ]]; then ((s<0)) && s=$i; ((i-s+1>n)) && { b=$s; n=$((i-s+1)); }; else s=-1; fi; done; local IFS=:; ((n<2)) && REPLY="${g[*]}" || REPLY="${g[*]:0:b}::${g[*]:b+n}"; }; _sa(){ local h=${2%:*} o=$((16#${2##*:})) w i; local -a G=(); ((o)) || o='*'; if [[ $1 == *6 ]]; then for ((i=0;i<32;i+=8)); do w=${h:i:8}; G+=(${w:6:2}${w:4:2} ${w:2:2}${w:0:2}); done; _f6 "${G[@]}"; REPLY="[$REPLY]:$o"; else REPLY=$((16#${h:6:2})).$((16#${h:4:2})).$((16#${h:2:2})).$((16#${h:0:2})):$o; fi; }; printf '%-5s %-30s %-30s %-11s %-10s %s\n' Proto 'Local Address' 'Foreign Address' State User PID/Program; for t in tcp tcp6 udp udp6; do { read -r; while read -r -a f; do ((${#f[@]}>=10)) || continue; s=${f[3]}; [[ $t == tcp* ]] && w=0A || w=07; ((L)) && [[ $s != "$w" ]] && continue; if [[ $t == tcp* ]]; then s=${S[$s]:-$s}; else [[ $s == 01 ]] && s=ESTABLISHED || s=; fi; _sa $t ${f[1]}; l=$REPLY; _sa $t ${f[2]}; printf '%-5s %-30s %-30s %-11s %-10s %s\n' "$t" "$l" "$REPLY" "$s" "${U[${f[7]}]:-${f[7]}}" "${O[${f[9]}]:--}"; done; } </proc/net/$t; done; ((I)) && echo "[i] only sockets of your own processes are mapped to a PID; others show -" || echo "[i] kernel has no fdinfo ino: field (needs 5.14+), so PID/Program is unavailable") 2>/dev/null
```

**Listening only** (`L=1`):

bash

```bash
(set +euf; IFS=$' \t\n'; L=1; unset U O S; declare -A U=() O=() S=([01]=ESTABLISHED [02]=SYN_SENT [03]=SYN_RECV [04]=FIN_WAIT1 [05]=FIN_WAIT2 [06]=TIME_WAIT [07]=CLOSE [08]=CLOSE_WAIT [09]=LAST_ACK [0A]=LISTEN [0B]=CLOSING [0C]=NEW_SYN_RECV); I=0; while IFS=$': \t' read -r k v; do [[ $k == ino ]] && I=1; done </proc/self/fdinfo/2; while IFS=: read -r n _ u _; do [[ -n $u && -z ${U[$u]} ]] && U[$u]=$n; done </etc/passwd; for p in /proc/[0-9]*; do [[ -O $p && -r $p/fd && -x $p/fd ]] || continue; c=; read -r c <$p/comm; c=${c//[[:cntrl:]]/?}; for x in $p/fdinfo/[0-9]*; do [[ -S $p/fd/${x##*/} ]] || continue; while IFS=$': \t' read -r k v; do [[ $k == ino ]] && { O[$v]+="${O[$v]:+,}${p#/proc/}/$c"; break; }; done <$x; done; done; _f6(){ local -a g=(); local x i s=-1 b=-1 n=0; for x; do printf -v x %x $((16#$x)); g+=($x); done; if [[ "${g[*]:0:6}" == "0 0 0 0 0 ffff" ]]; then REPLY=::ffff:$((16#${g[6]}>>8)).$((16#${g[6]}&255)).$((16#${g[7]}>>8)).$((16#${g[7]}&255)); return; fi; for ((i=0;i<8;i++)); do if [[ ${g[i]} == 0 ]]; then ((s<0)) && s=$i; ((i-s+1>n)) && { b=$s; n=$((i-s+1)); }; else s=-1; fi; done; local IFS=:; ((n<2)) && REPLY="${g[*]}" || REPLY="${g[*]:0:b}::${g[*]:b+n}"; }; _sa(){ local h=${2%:*} o=$((16#${2##*:})) w i; local -a G=(); ((o)) || o='*'; if [[ $1 == *6 ]]; then for ((i=0;i<32;i+=8)); do w=${h:i:8}; G+=(${w:6:2}${w:4:2} ${w:2:2}${w:0:2}); done; _f6 "${G[@]}"; REPLY="[$REPLY]:$o"; else REPLY=$((16#${h:6:2})).$((16#${h:4:2})).$((16#${h:2:2})).$((16#${h:0:2})):$o; fi; }; printf '%-5s %-30s %-30s %-11s %-10s %s\n' Proto 'Local Address' 'Foreign Address' State User PID/Program; for t in tcp tcp6 udp udp6; do { read -r; while read -r -a f; do ((${#f[@]}>=10)) || continue; s=${f[3]}; [[ $t == tcp* ]] && w=0A || w=07; ((L)) && [[ $s != "$w" ]] && continue; if [[ $t == tcp* ]]; then s=${S[$s]:-$s}; else [[ $s == 01 ]] && s=ESTABLISHED || s=; fi; _sa $t ${f[1]}; l=$REPLY; _sa $t ${f[2]}; printf '%-5s %-30s %-30s %-11s %-10s %s\n' "$t" "$l" "$REPLY" "$s" "${U[${f[7]}]:-${f[7]}}" "${O[${f[9]}]:--}"; done; } </proc/net/$t; done; ((I)) && echo "[i] only sockets of your own processes are mapped to a PID; others show -" || echo "[i] kernel has no fdinfo ino: field (needs 5.14+), so PID/Program is unavailable") 2>/dev/null
```

**Reads** `/proc/net/{tcp,tcp6,udp,udp6}`, and `/proc/<pid>/fd` + `/proc/<pid>/fdinfo` **for your own processes only**.

**Interpret** — columns: `Proto`, `Local Address`, `Foreign Address`, `State`, `User`, `PID/Program`.

- **State** `LISTEN` = a service waiting; `ESTABLISHED` = a live connection. UDP shows `ESTABLISHED` only if the socket is connected.
- **Local Address** `0.0.0.0:port` / `[::]:port` = listening on all interfaces (network-reachable); `127.0.0.1:port` = localhost only.
- **User** is the socket owner from the `/proc/net` table — available even when you cannot see the process.
- **PID/Program** shows `-` for sockets your user does not own.

**Flags** — a service on `0.0.0.0` is externally reachable; one on `127.0.0.1` is local-only (often an admin port); an ESTABLISHED link to an unexpected remote is worth tracing to its owner.

### 4b. Root

**Listening only** (`L=1`):

bash

```bash
(set +euf; IFS=$' \t\n'; L=1; unset U O S; declare -A U=() O=() S=([01]=ESTABLISHED [02]=SYN_SENT [03]=SYN_RECV [04]=FIN_WAIT1 [05]=FIN_WAIT2 [06]=TIME_WAIT [07]=CLOSE [08]=CLOSE_WAIT [09]=LAST_ACK [0A]=LISTEN [0B]=CLOSING [0C]=NEW_SYN_RECV); I=0; while IFS=$': \t' read -r k v; do [[ $k == ino ]] && I=1; done </proc/self/fdinfo/2; while IFS=: read -r n _ u _; do [[ -n $u && -z ${U[$u]} ]] && U[$u]=$n; done </etc/passwd; for p in /proc/[0-9]*; do [[ -r $p/fd && -x $p/fd ]] || continue; c=; read -r c <$p/comm; c=${c//[[:cntrl:]]/?}; for x in $p/fdinfo/[0-9]*; do [[ -S $p/fd/${x##*/} ]] || continue; while IFS=$': \t' read -r k v; do [[ $k == ino ]] && { O[$v]+="${O[$v]:+,}${p#/proc/}/$c"; break; }; done <$x; done; done; _f6(){ local -a g=(); local x i s=-1 b=-1 n=0; for x; do printf -v x %x $((16#$x)); g+=($x); done; if [[ "${g[*]:0:6}" == "0 0 0 0 0 ffff" ]]; then REPLY=::ffff:$((16#${g[6]}>>8)).$((16#${g[6]}&255)).$((16#${g[7]}>>8)).$((16#${g[7]}&255)); return; fi; for ((i=0;i<8;i++)); do if [[ ${g[i]} == 0 ]]; then ((s<0)) && s=$i; ((i-s+1>n)) && { b=$s; n=$((i-s+1)); }; else s=-1; fi; done; local IFS=:; ((n<2)) && REPLY="${g[*]}" || REPLY="${g[*]:0:b}::${g[*]:b+n}"; }; _sa(){ local h=${2%:*} o=$((16#${2##*:})) w i; local -a G=(); ((o)) || o='*'; if [[ $1 == *6 ]]; then for ((i=0;i<32;i+=8)); do w=${h:i:8}; G+=(${w:6:2}${w:4:2} ${w:2:2}${w:0:2}); done; _f6 "${G[@]}"; REPLY="[$REPLY]:$o"; else REPLY=$((16#${h:6:2})).$((16#${h:4:2})).$((16#${h:2:2})).$((16#${h:0:2})):$o; fi; }; ((EUID)) && echo "[!] not root: other users' sockets show -"; printf '%-5s %-30s %-30s %-11s %-10s %s\n' Proto 'Local Address' 'Foreign Address' State User PID/Program; for t in tcp tcp6 udp udp6; do { read -r; while read -r -a f; do ((${#f[@]}>=10)) || continue; s=${f[3]}; [[ $t == tcp* ]] && w=0A || w=07; ((L)) && [[ $s != "$w" ]] && continue; if [[ $t == tcp* ]]; then s=${S[$s]:-$s}; else [[ $s == 01 ]] && s=ESTABLISHED || s=; fi; _sa $t ${f[1]}; l=$REPLY; _sa $t ${f[2]}; printf '%-5s %-30s %-30s %-11s %-10s %s\n' "$t" "$l" "$REPLY" "$s" "${U[${f[7]}]:-${f[7]}}" "${O[${f[9]}]:--}"; done; } </proc/net/$t; done; ((I)) || echo "[i] kernel has no fdinfo ino: field (needs 5.14+), so PID/Program is unavailable") 2>/dev/null
```

**All sockets:**

bash

```bash
(set +euf; IFS=$' \t\n'; L=0; unset U O S; declare -A U=() O=() S=([01]=ESTABLISHED [02]=SYN_SENT [03]=SYN_RECV [04]=FIN_WAIT1 [05]=FIN_WAIT2 [06]=TIME_WAIT [07]=CLOSE [08]=CLOSE_WAIT [09]=LAST_ACK [0A]=LISTEN [0B]=CLOSING [0C]=NEW_SYN_RECV); I=0; while IFS=$': \t' read -r k v; do [[ $k == ino ]] && I=1; done </proc/self/fdinfo/2; while IFS=: read -r n _ u _; do [[ -n $u && -z ${U[$u]} ]] && U[$u]=$n; done </etc/passwd; for p in /proc/[0-9]*; do [[ -r $p/fd && -x $p/fd ]] || continue; c=; read -r c <$p/comm; c=${c//[[:cntrl:]]/?}; for x in $p/fdinfo/[0-9]*; do [[ -S $p/fd/${x##*/} ]] || continue; while IFS=$': \t' read -r k v; do [[ $k == ino ]] && { O[$v]+="${O[$v]:+,}${p#/proc/}/$c"; break; }; done <$x; done; done; _f6(){ local -a g=(); local x i s=-1 b=-1 n=0; for x; do printf -v x %x $((16#$x)); g+=($x); done; if [[ "${g[*]:0:6}" == "0 0 0 0 0 ffff" ]]; then REPLY=::ffff:$((16#${g[6]}>>8)).$((16#${g[6]}&255)).$((16#${g[7]}>>8)).$((16#${g[7]}&255)); return; fi; for ((i=0;i<8;i++)); do if [[ ${g[i]} == 0 ]]; then ((s<0)) && s=$i; ((i-s+1>n)) && { b=$s; n=$((i-s+1)); }; else s=-1; fi; done; local IFS=:; ((n<2)) && REPLY="${g[*]}" || REPLY="${g[*]:0:b}::${g[*]:b+n}"; }; _sa(){ local h=${2%:*} o=$((16#${2##*:})) w i; local -a G=(); ((o)) || o='*'; if [[ $1 == *6 ]]; then for ((i=0;i<32;i+=8)); do w=${h:i:8}; G+=(${w:6:2}${w:4:2} ${w:2:2}${w:0:2}); done; _f6 "${G[@]}"; REPLY="[$REPLY]:$o"; else REPLY=$((16#${h:6:2})).$((16#${h:4:2})).$((16#${h:2:2})).$((16#${h:0:2})):$o; fi; }; ((EUID)) && echo "[!] not root: other users' sockets show -"; printf '%-5s %-30s %-30s %-11s %-10s %s\n' Proto 'Local Address' 'Foreign Address' State User PID/Program; for t in tcp tcp6 udp udp6; do { read -r; while read -r -a f; do ((${#f[@]}>=10)) || continue; s=${f[3]}; [[ $t == tcp* ]] && w=0A || w=07; ((L)) && [[ $s != "$w" ]] && continue; if [[ $t == tcp* ]]; then s=${S[$s]:-$s}; else [[ $s == 01 ]] && s=ESTABLISHED || s=; fi; _sa $t ${f[1]}; l=$REPLY; _sa $t ${f[2]}; printf '%-5s %-30s %-30s %-11s %-10s %s\n' "$t" "$l" "$REPLY" "$s" "${U[${f[7]}]:-${f[7]}}" "${O[${f[9]}]:--}"; done; } </proc/net/$t; done; ((I)) || echo "[i] kernel has no fdinfo ino: field (needs 5.14+), so PID/Program is unavailable") 2>/dev/null
```

**Output** (listening, root)

text

```text
Proto Local Address                  Foreign Address                State       User       PID/Program\ntcp   127.0.0.1:42051                0.0.0.0:*                      LISTEN      root       376/environment-man\ntcp   0.0.0.0:2024                   0.0.0.0:*                      LISTEN      root       -\ntcp   127.0.0.1:35909                0.0.0.0:*                      LISTEN      root       411/claude
```

**Interpret** — same columns, but now **every** socket maps to its owning `PID/Program` because root can read all of `/proc/<pid>/fd`.

**Flags**

- A `-` in the PID column **even as root** means the owning process is outside your view — classically a socket held in **another namespace/container**, or a kernel socket. The `:2024` line above is exactly that.
- Cross-reference each `LISTEN` with Step 5 to name the service; an unexplained listener is the highest-value finding.

> [!note] When PID/Program is empty for everything If **all** rows show `-`, the kernel lacks the fdinfo `ino:` field (pre-5.14). The command prints a one-line notice. Addresses/states/users are still accurate; only process attribution is lost.



## Processes

### 5a. Standard user (like `ps -ef`)

**Reads** `/proc/<pid>/{stat,status,cmdline}`, `/etc/passwd`, `/proc/self/mounts`

```bash
(set +euf; IFS=$' \t\n'; X=0; unset U P f a; declare -A U=(); P=(); while IFS=: read -r n _ u _; do [[ -n $u && -z ${U[$u]} ]] && U[$u]=$n; done </etc/passwd; for p in /proc/[0-9]*; do P[${p#/proc/}]=1; done; printf '%-10s %7s %7s %s %-8s %10s %s\n' USER PID PPID S TTY TIME CMD; for p in "${!P[@]}"; do read -r st </proc/$p/stat || continue; c=${st#*\(}; c=${c%\)*}; r=${st##*\) }; f=($r); e='?'; while IFS=$'\t' read -r k _ v _; do [[ $k == Uid: ]] && { e=$v; break; }; done </proc/$p/status; ((X)) && [[ $e != "$EUID" ]] && continue; T=${f[4]}; M=$(( (T>>8)&0xfff )); m=$(( (T&0xff)|((T>>12)&0xfff00) )); if ((T==0)); then y='?'; elif ((M>=136 && M<=143)); then y=pts/$(( (M-136)*256+m )); elif ((M==4)); then ((m<64)) && y=tty$m || y=ttyS$((m-64)); else y=$M:$m; fi; t=$(( (f[11]+f[12])/100 )); printf -v tm '%02d:%02d:%02d' $((t%86400/3600)) $((t%3600/60)) $((t%60)); ((t>=86400)) && tm=$((t/86400))-$tm; a=(); mapfile -d '' -t a </proc/$p/cmdline; ((${#a[@]})) && x="${a[*]}" || x="[$c]"; printf '%-10s %7s %7s %s %-8s %10s %s\n' "${U[$e]:-$e}" "$p" "${f[1]}" "${f[0]}" "$y" "$tm" "${x//[[:cntrl:]]/?}"; done; o=; while read -r _ t y q _; do [[ $t == /proc && $y == proc ]] && o=$q; done </proc/self/mounts; case ,$o, in *,hidepid=0,*|*,hidepid=off,*) ;; *,hidepid=*) o=${o#*hidepid=}; echo "[i] /proc is mounted with hidepid=${o%%,*}: other users' processes are hidden";; esac) 2>/dev/null
```

**Only your own** (`X=1`):

**Interpret**

- **S** process state: `R` running, `S` sleeping, `D` uninterruptible (usually I/O), `Z` zombie, `T` stopped, `I` idle kernel thread.
- **TTY** controlling terminal (`pts/N`), or `?` for none (daemon, kernel thread, or a session you can't see).
- **TIME** cumulative CPU time — high values flag CPU-heavy processes.
- **CMD** full command line; `[name]` in brackets = a kernel thread (no userland cmdline).
- **PPID** lets you rebuild the tree: who launched what.

**Flags** — a trailing note **`/proc is mounted with hidepid=…`** means you are not seeing other users' processes; a shell/interpreter (`bash`, `python`, `nc`) on a `pts/N` you don't own = **another interactive session** (go to Step 6); a listener PID from Step 4 appears here with its full command line; secrets sometimes sit in CMD (passwords as arguments).


### 5b. Root (adds FDS, CAPS, CWD)

```bash
(set +euf; IFS=$' \t\n'; shopt -s nullglob; unset U P f a z; declare -A U=(); P=(); while IFS=: read -r n _ u _; do [[ -n $u && -z ${U[$u]} ]] && U[$u]=$n; done </etc/passwd; for p in /proc/[0-9]*; do P[${p#/proc/}]=1; done; L=40; read -r L </proc/sys/kernel/cap_last_cap; F=$(( (1<<(L+1))-1 )); ((EUID)) && echo "[!] not root: FDS and CWD show ? for other users' processes"; printf '%-10s %7s %7s %s %-8s %10s %5s %-4s %-24s %s\n' USER PID PPID S TTY TIME FDS CAPS CWD CMD; for p in "${!P[@]}"; do read -r st </proc/$p/stat || continue; c=${st#*\(}; c=${c%\)*}; r=${st##*\) }; f=($r); e='?' ce=; while IFS=$'\t' read -r k j v _; do case $k in Uid:) e=$v;; CapEff:) ce=$j; break;; esac; done </proc/$p/status; T=${f[4]}; M=$(( (T>>8)&0xfff )); m=$(( (T&0xff)|((T>>12)&0xfff00) )); if ((T==0)); then y='?'; elif ((M>=136 && M<=143)); then y=pts/$(( (M-136)*256+m )); elif ((M==4)); then ((m<64)) && y=tty$m || y=ttyS$((m-64)); else y=$M:$m; fi; t=$(( (f[11]+f[12])/100 )); printf -v tm '%02d:%02d:%02d' $((t%86400/3600)) $((t%3600/60)) $((t%60)); ((t>=86400)) && tm=$((t/86400))-$tm; n='?'; [[ -r /proc/$p/fd && -x /proc/$p/fd ]] && { z=(/proc/$p/fd/*); n=${#z[@]}; }; w='?'; builtin cd /proc/$p/cwd && builtin cd -P . && w=$PWD; [[ $w == //* ]] && w=${w#/}; [[ $w == /proc/* ]] && w='(deleted)'; q='?'; [[ -n $ce ]] && { q=$((16#$ce)); ((q==0)) && q=- || { ((q==F)) && q=full || q=part; }; }; a=(); mapfile -d '' -t a </proc/$p/cmdline; ((${#a[@]})) && x="${a[*]}" || x="[$c]"; printf '%-10s %7s %7s %s %-8s %10s %5s %-4s %-24s %s\n' "${U[$e]:-$e}" "$p" "${f[1]}" "${f[0]}" "$y" "$tm" "$n" "$q" "${w//[[:cntrl:]]/?}" "${x//[[:cntrl:]]/?}"; done) 2>/dev/null
```


**Interpret** — three root-only columns on top of 5a:

- **FDS** open file-descriptor count. Very high = a busy server holding many files/sockets; `0` is typical of kernel threads.
- **CAPS** `full` / `part` / `-` — the capability posture of each process. A `part`/`full` **non-root** service is a more interesting target than a plain unprivileged one.
- **CWD** working directory, or `(deleted)` if that directory was removed (process may be hiding, or its deploy dir was cleaned). CWD often reveals **where an application lives** on disk.

**Flags** — a non-root user running a `full`/`part`-capability process; a CWD in `/tmp`, `/dev/shm` or `(deleted)`; a high-`FDS` server whose CWD points at an app directory worth reading.



