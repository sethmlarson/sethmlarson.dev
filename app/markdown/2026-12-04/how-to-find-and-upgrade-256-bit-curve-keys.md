# How to find and upgrade SSH and PGP keys using P-256, ED25519, and Curve25519

Note that there are **two** current concerns with cryptography
that are relevant right now (Dec 4th, 2026):

* Post-Quantum Cryptography (PQC)
* 256-bit Elliptic Curves (EC) such as P-256, ED25519, and Curve25519

This blog post focuses on the second topic. However, while you're already making changes
to your SSH configuration you can enable post-quantum *key exchange* 
by adding this line to your `ssh_config` for OpenSSH 9.9+:

```
Host *
    ...
    KexAlgorithms mlkem768x25519-sha256
```

GitHub already supports this algorithm for *key exchange*.
You can test that it's working like so:

```terminaloutput
ssh -v git@github.com 2> >(grep 'kex: algorithm')
debug1: kex: algorithm: mlkem768x25519-sha256
```

If you see anything except `mlkem768x25519-sha256`
after `kex: algorithm` then your SSH configuration
change hasn't taken effect, maybe your config is elsewhere?

Covered more below, post-quantum algorithms for
*authentication* (and even P-384, frustratingly) are not
well-supported today by SSH clients, servers, hardware keys, and password
managers meaning most of us can't start using a quantum-safe
algorithm yet. I am hopeful that will change rapidly with the
news of 256-bit elliptic curve security.

<!-- more -->

Probably the strongest evidence that there exists an expensive break
of 256-bit elliptic curves arrived yesterday, [Google announced that
root and intermediate CA certificates](https://blog.google/security/keeping-https-connections-safe-in-chrome/) (read: "long-lived") that used
the ECDSA P-256 curve would not be accepted after March 17, 2027.
This is ~100 days (a very short timespan for anything that affects "all CAs")
and [would affect ~25% of all web traffic](https://unmitigatedrisk.com/2026/12/why-your-ca-is-about-to-have-a-busy-december/), which is not something one would do for no reason.

Speaking of long-lived keys, SSH and PGP keys are similar to root and intermediate CA
certificates in that way. I don't think this is a "drop everything and do this now"
situation, but the timeline of "next three months" seems prudent.
Here's how to find keys that you should upgrade
on your system:

<!-- more -->

```shell
ssh-add -L | grep -E '^[^ ]*(nistp256|25519)' | grep -vE '^[^ ]*ml-?dsa'
```

This command finds P-256, ED25519, and Curve25519 keys that are registered with
your SSH agent. The same is true for PGP keys, if you have those on your system:

```
gpg -k --keyid-format long | grep -E '^(pub|sub|sec|ssb)[#>]? +[^/ ]*(25519|256)' | grep -viE 'ky[0-9]|dil[0-9]|ml-?kem|ml-?dsa'
```


Here's what running these two commands returns on my computer as of this morning:

```shell
$ ssh-add -L | grep -E '^[^ ]*(nistp256|25519)' | grep -vE '^[^ ]*ml-?dsa'
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINzmaKr8fHsDNPeht128GMbA+fe53pjYbPgS0V8dhjfK SSH

$ gpg -k --keyid-format long | grep -E '^(pub|sub|sec|ssb)[#>]? +[^/ ]*(25519|256)' | grep -viE 'ky[0-9]|dil[0-9]|ml-?kem|ml-?dsa'
```

Okay, so my SSH key is using ED25519 meaning a 256-bit elliptic curve. Running `gpg` didn't detect any hits and digging
in deeper it seems my PGP key is using RSA-4096 which is not a concern for *today*.
Okay, so let's upgrade the SSH key now. Unfortunately I'm not able to generate
quantum-safe SSH keys yet (`ssh -Q key | grep -i mldsa` is empty), Ubuntu 26.04.1 ships
10.2p1, but support for `mldsa44-ed25519` in OpenSSH 10.6p2.

GitHub doesn't support ML-DSA for SSH yet ([SSH ML-DSA is still an IETF draft](https://datatracker.ietf.org/doc/draft-sfluhrer-ssh-mldsa/)).
If [GitHub supports `mldsa44-ed25519` SSH keys](https://github.com/orgs/community/discussions/214623) at the time you're reading this then use `ssh-keygen -t mldsa44-ed25519 ...`, otherwise proceed with P-384 or RSA-4096.

You can generate a P-384 elliptic curve SSH key like so:

```
ssh-keygen -t ecdsa -b 384 -C '(comment)' (...options for encryption like '-a 100')
```

Note that if you're generating a new key with a hardware key (`-sk` suffix) please check that the
generated key is *actually using P-384*, OpenSSH will ignore
the `-b` option for hardware keys. From the OpenSSH `-b` manpage:

> "ECDSA-SK, Ed25519 and Ed25519-SK keys have a fixed length and the -b flag will be ignored."

After you generate the file locally, [register the SSH key with your password
manager](https://jola.dev/posts/you-cant-afford-ssh-keys-disk)
and remove the files from your filesystem. Funnily enough, this is how I
discovered that [Bitwarden only supports ED25519 and RSA SSH keys](https://bitwarden.com/help/about-ssh/). It pains me to say that
having an RSA-4096 key is a decent stop-gap at this point until you
can upgrade to a quantum-safe key across both your <nobr>hardware key / password manager</nobr>
and services you're using the key with.

After you've generated and tested using your new key then don't forget to unregister
your now unused key with services and removing the key from your SSH agent, computer, etc.

Thank you to [William Woodruff](https://yossarian.net/) for reviewing this document prior to publication.
