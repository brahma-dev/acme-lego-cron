# acme-lego-cron

[![github-actions](https://github.com/brahma-dev/acme-lego-cron/workflows/build/badge.svg)](https://github.com/brahma-dev/acme-lego-cron/actions)

Dockerized [Lego](https://go-acme.github.io/lego/) with cron. Caters to DNS ACME challenge; other challenges can be worked out using `LEGO_ARGS`.

## Environment variables

Environment variables are used to control various steps of the automation process.

## Lego

| Name | Default value | Description | Corresponds to `lego` argument |
|:-------:|:---------------:|:---------:|:---------:|
| `STAGING` | `0` |  Whether to use production or staging LetsEncrypt endpoint. 0 for production, 1 for staging
| `KEY_TYPE` | `ec384` | Type of key. | `--key-type`
| `DOMAINS` | `""` | Domains (delimited by ';' ) | `--domains`, `-d`
| `EMAIL_ADDRESS` | `""` | Email used for registration and recovery contact. | `--email`, `-m`
| `PROVIDER` | `""` | DNS Provider. Valid values are:<br/>`onecloudru`,`com35`,`dns51`,`abion`,`active24`,`edgedns`,<br/>`alidns`,`aliesa`,`allinkl`,`alwaysdata`,`lightsail`,<br/>`route53`,`anexia`,`safedns`,`artfiles`,`arvancloud`,<br/>`auroradns`,`autodns`,`axelname`,`azion`,`azuredns`,<br/>`baiducloud`,`beget`,`binarylane`,`bindman`,`bluecat`,<br/>`bluecatv2`,`bookmyname`,`bunny`,`checkdomain`,`civo`,<br/>`cloudru`,`cloudruevolution`,`clouddns`,`cloudflare`,<br/>`cloudns`,`cloudpress`,`comlaude`,`connbyte`,`conoha`,<br/>`conohav3`,`constellix`,`contabo`,`corenetworks`,`cpanel`,<br/>`curanet`,`czechia`,`dandomain`,`ddnss`,`derak`,`desec`,<br/>`designate`,`digitalocean`,`dinahosting`,`directadmin`,<br/>`dnsmadeeasy`,`dnsupdate`,`dnsla`,`dnsservices`,`dnscale`,<br/>`dnsexit`,`dnshomede`,`dnsimple`,`dnsmint`,`domainchief`,<br/>`dode`,`domainmr`,`domeneshop`,`dondominio`,`dreamhost`,<br/>`duckdns`,`dyn`,`dynadot`,`dyndnsfree`,`dynu`,`easydns`,<br/>`edgecdnx`,`edgecenter`,`efficientip`,`epik`,`eurodns`,<br/>`euserv`,`excedo`,`exoscale`,`exec`,`f5xc`,`feno`,`fornex`,<br/>`freemyip`,`namesurfer`,`gcore`,`ghostingcz`,`ghostingrs`,<br/>`gandi`,`gandiv5`,`gehirn`,`gigahostno`,`glesys`,`gname`,<br/>`godaddy`,`godaddyv3`,`gcloud`,`gravity`,`gyro`,`hetzner`,<br/>`hostingde`,`hostingnl`,`hostinger`,`hosttech`,`hostup`,<br/>`httpreq`,`httpnet`,`huaweicloud`,`hurricane`,`hyperone`,<br/>`ibmcloud`,`iijdpf`,`infoblox`,`infomaniak`,`internetbs`,<br/>`inwx`,`ionos`,`ionoscloud`,`ipv64`,`ispconfig`,<br/>`ispconfigddns`,`jdcloud`,`joker`,`acmedns`,`katapult`,<br/>`keyhelp`,`leaseweb`,`liara`,`limacity`,`linode`,<br/>`liquidweb`,`loopia`,`luadns`,`mailinabox`,`manageengine`,<br/>`manual`,`metaname`,`metaregistrar`,`mijnhost`,`mittwald`,<br/>`muumuu`,`myaddr`,`mydnsjp`,`myra`,`mythicbeasts`,<br/>`namedotcom`,`namecheap`,`nameocean`,`namesilo`,`nanelo`,<br/>`nearlyfreespeech`,`nederhost`,`neodigit`,`netcup`,<br/>`netcupv1`,`netlify`,`netnod`,`nexdns`,`ngenix`,<br/>`nicmanager`,`nifcloud`,`njalla`,`noderings`,`nodion`,<br/>`nordname`,`norisnetwork`,`ns1`,`octenium`,`omglol`,<br/>`onlinenet`,`otc`,`openprovider`,`opusdns`,`oraclecloud`,<br/>`ovh`,`plesk`,`pointdns`,`porkbun`,`poweradmin`,`pdns`,<br/>`primedns`,`rackspace`,`rage4`,`rainyun`,`rcodezero`,<br/>`regru`,`regfish`,`regnames`,`regtons`,`rimuhosting`,<br/>`nicru`,`sakuracloud`,`scaleway`,`scannet`,`selectel`,<br/>`selectelv2`,`selfhostde`,`selfhostdev2`,`servercow`,<br/>`shellrent`,`shellrentv3`,`simply`,`siteeu`,`sonic`,<br/>`spaceship`,`stackpath`,`stationcz`,`subreg`,`syse`,<br/>`technitium`,`tele3`,`tencentcloud`,`edgeone`,<br/>`timewebcloud`,`tldsafrica`,`todaynic`,`totaluptime`,<br/>`transip`,`ucloud`,`ultradns`,`uniteddomains`,`variomedia`,<br/>`veesp`,`vegadns`,`vercel`,`versio`,`vinyldns`,<br/>`virtualname`,`vkcloud`,`volcengine`,`vscale`,`vultr`,<br/>`wannafind`,`webglobe`,`webnamesca`,`webnamesru`,<br/>`websupport`,`wedos`,`westcn`,`xinnet`,`yandex360`,<br/>`yandexcloud`,`yandex`,`zilore`,`zoneee`,`zoneedit`,<br/>`zonomi`| `--dns`
| `DNS_TIMEOUT` | `10` | Set the DNS timeout value to a specific value in seconds. | `--dns-timeout`.
| `LEGO_ARGS` | `""` | Send arguments directly to lego, e.g. `"--dns.propagation.wait"` or `"--dns.resolvers 1.1.1.1"` |

--------------------

## Non-root user

> [!IMPORTANT]
> Starting from version **v5**, this image uses `supercronic` instead of the standard `crond`. This allows for better signal handling and the ability to run as a non-root user.

This image defaults to `root` to ensure backward compatibility and ease of use with volume mounts. However, it uses `supercronic` which allows it to run as any UID.

To run as a non-root user, simply set the `user` in your docker-compose or docker run command. You **must** ensure the mounted volume (e.g. `./letsencrypt`) is writable by the UID you choose.

```yaml
services:
  lego:
    image: brahmadev/acme-lego-cron:latest
    user: "1000:1000"
    # ...
```

```bash
# Before running as UID 1000
chown -R 1000:1000 ./letsencrypt
```

## Hooks

You can mount a shell script to /app/hook.sh to run whenever a cert is issued. This image comes with bash/curl/wget/jq preinstalled.

## Examples

This example get one certificate for `*.example.com` and `example.com` using cloudflare dns :

- Use staging endpoint during development.


```yaml
services:
  lego:
    image: brahmadev/acme-lego-cron:latest
    environment:
      STAGING: 1
      DOMAINS: "example.com;*.example.com"
      EMAIL_ADDRESS: user@example.com
      CLOUDFLARE_DNS_API_TOKEN: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
      PROVIDER: cloudflare
      LEGO_ARGS: "--dns.propagation.wait 90s --dns.resolvers 1.1.1.1"
    volumes:
      - ./letsencrypt:/letsencrypt
```
With hook: Check [hook.sh](https://github.com/brahma-dev/acme-lego-cron/blob/main/app/hook.sh "hook.sh") for an example.
```yaml
services:
  nginx:
    container_name: nginx01
    image: nginx:alpine
    ports:
    - mode: host
      published: 443
      target: 443
    - mode: host
      published: 80
      target: 80
    volumes:
      - ./html/:/var/www/html
      - ./nginx-example.conf:/etc/nginx/conf.d/default.conf
      - "./letsencrypt:/letsencrypt"
  lego:
    image: brahmadev/acme-lego-cron:latest
    environment:
      STAGING: 1
      DOMAINS: "example.com;*.example.com"
      EMAIL_ADDRESS: user@example.com
      CLOUDFLARE_DNS_API_TOKEN: XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
      PROVIDER: cloudflare
      LEGO_ARGS: "--dns.propagation.wait 90s --dns.resolvers 1.1.1.1"
    volumes:
      - ./hook.sh:/app/hook.sh
      - /var/run/docker.sock:/var/run/docker.sock
      - ./letsencrypt:/letsencrypt
```
