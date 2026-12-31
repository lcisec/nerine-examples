# nerine-examples

Example scripts for [Nerine](https://lcisec.dev/products/nerine). A script is a plain text
file. It holds a request and the checks the response has to pass.

The scripts in `tests/` are single files, each one demonstrating a part of the language.
[`spec-driven/`](spec-driven) is a longer worked example that uses Nerine to hold an LLM
agent to a specification while it builds a web application. [`writing-tests/`](writing-tests)
holds a reference for handing an LLM a specification and getting Nerine scripts back.

## Try it now

These examples run under **Nerine Professional**, and the trial license below runs the
Professional edition. No email, no account: the license key is an offline signature that
expires on **2027-03-31**.

From a clone of this repo, on Linux (x86_64):

```
curl -L -o nerine-pro_linux_amd64.tar.gz https://lcisec.dev/download/nerine-pro/linux/amd64/license_2WUYX3BMWQ5D7GZQPVTXN6AFC2EZAJD3GH5IA4AZMBFA6BGNZUIA
tar -xvzf nerine-pro_linux_amd64.tar.gz
export NERINE_LICENSE=NRUWGZLOONSV6MSXKVMVQM2CJVLVCNKEG5DVUUKQKZKFQTRWIFDEGMSFLJAUURBTI5EDKSKBGRAVUTKCIZATMQSHJZNFKSKBPR6HA4TPMR2WG5C7JE2FUWCSJ5JESRCBIY3EGT2KLA3UYNKTIZFVKNKRJZBVOSSHKVCECT2QIJNFORKWLFCVMSCOGZKFSVCPIZAXY7DUOJUWC3BONRUWGZLOONSXY7BRHAYDMNBVGM2DKNA.MY6LS2VSH7Z2N5QNIV7LIMVADP26R6FPZ2NE7NM2K72U6SMIMYOONL3HQ7YZK2INJG5RYFYP65UOVDRLSAWDJLUX5LL7X3QYHU6X2DA
./nerine-pro_linux_amd64 -S targets.txt tests/security-headers.txt
```

That runs the security-header checks against every server in `targets.txt`. The `-S`
flag (one script, a file of servers) is a Professional feature, and the run passes on a
fresh clone.

For another platform, swap `linux/amd64` in the URL for `linux/arm64`, `darwin/amd64`
(Intel macOS), or `darwin/arm64` (Apple Silicon); the extracted binary is named to match
(`nerine-pro_darwin_arm64`, and so on).

### Verifying the download

Each archive also contains a minisign signature file, `<binary>.minisig`, next to the
binary. To check that what you downloaded is the binary we built, unmodified:

```
minisign -Vm nerine-pro_linux_amd64 -P RWQU2gh4P3PliazgjrUbfK3jzZulf0e00aTlgjm1INY/OLzC/NeD7igz
```

Substitute the binary you extracted (its name encodes your platform, as above). Install
minisign with your package manager — `brew install minisign`, `apt install minisign`, or
see <https://jedisct1.github.io/minisign/> — and run this from the directory holding the
extracted files. A valid signature prints a confirmation; anything else means the download
was altered or corrupted. The same key is in the manual and is the `NERINE_PUBLIC_KEY`
variable the CI workflows verify with.

## The scripts

| Script | Edition | What it demonstrates | What it asserts |
|---|---|---|---|
| [`tests/up.txt`](tests/up.txt) | Professional / Enterprise | The smallest script that does anything, which is one request with no checks written out | The target answers and returns `200` |
| [`tests/nav.txt`](tests/nav.txt) | Any | Checking page content across several pages in one script | Five pages on lcisec.com return `200` and carry all six navigation links |
| [`tests/security-headers.txt`](tests/security-headers.txt) | Professional / Enterprise | Header checks, including negative checks and a regex | CSP falls back to `'self'` and allows no wildcard source, no `unsafe-inline`, and no `unsafe-eval`. HSTS sets a max age, covers subdomains, and preloads |
| [`tests/security-yoursite.txt`](tests/security-yoursite.txt) | Professional / Enterprise | A template to point at your own site | The `.well-known` files a site is expected to publish are served |

## Running them

Every test case carries an implicit `compare status == 200`. A request with no `compare`
lines still asserts that the request succeeded. That is the whole of `up.txt`.

A script that uses `${TARGET_SERVER}` needs a target. Use the `-s` flag for a single server
or the `-S` flag for a file of servers. Both flags are Nerine Professional and Enterprise.

```
nerine-pro -S targets.txt tests/security-headers.txt
```

This command checks the CSP and HSTS headers on every server in `targets.txt`.

`nav.txt` names its URLs directly, so it takes no target and runs under any version.

```
nerine tests/nav.txt
```

This command reads five pages on lcisec.com and fails if a navigation link is missing.

Nerine takes one file pattern, not a list of files. Quote the pattern so the shell hands it
to Nerine instead of expanding it first.

```
nerine-pro -S targets.txt "tests/*.txt"
```

This command runs all four scripts against every server in `targets.txt`.

`targets.txt` points at lcisec.dev. Run `up.txt`, `nav.txt`, or `security-headers.txt`
against it on a fresh clone and they pass.

Keep in mind, `security-yoursite.txt` is meant to fail. It asks for `.well-known` files that
most sites do not serve, and lcisec.dev serves one of the three. Point it at your own site
and delete the cases that do not apply to you.

## Building an application with an agent

[`spec-driven/`](spec-driven) holds a specification for a small task list API, six Nerine
scripts that cover it, and the instructions to hand an LLM agent. The agent writes the
application. The scripts decide whether it is finished, and the agent is told it may not
touch them.

Unlike the scripts above, this example ships no application to run against. The
specification and the scripts are the input, and the agent produces the rest. Like
`nav.txt`, the scripts name their URLs directly, so they take no target and run under any
edition. See [`spec-driven/README.md`](spec-driven/README.md).

## Writing tests with an LLM

[`writing-tests/REFERENCE.md`](writing-tests/REFERENCE.md) is a different kind of
reference: not an example to run, but a complete, self-contained description of the
Nerine scripting language, meant to be handed to an LLM in the same prompt as a
specification so the model can write the Nerine scripts that check it directly, with
nothing else. Where `spec-driven/` hands an agent a specification and scripts that
already exist and has it build the application those scripts hold it to, here there is
no application and no scripts yet — the model's job is to produce the scripts
themselves.
