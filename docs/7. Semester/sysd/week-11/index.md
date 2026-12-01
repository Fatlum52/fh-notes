---
title: "Week 11"
---

# Week 11 - Reliability Services

[Drehbuch](https://sgi.pages.fhnw.ch/moduluebersicht/2026hs/sysd/drehbuch.html)
[Aufgaben](https://spd.pages.fhnw.ch/module/sysd/assignments/system-design/index.html)

---

## Recap Assessment 11

- chaos-mesh.org
- da kann man crd machen um einen pod zu killen
- man kann das auch schedulen, umm alle 2 minuten eine pod zu killen
- danach sieht man im dashboard was so läuft
- alles was mir gelernt haben, sollten wir im normalbetrieb testen
- pods restarten ist empfehlenswert
- fan von chaos monkey ist mathias
- einige kritische punkte
  - solche tools müssen zb um ein bandwith throttel zu machen auf den linux kernel zugreifen, um die pid des pods heraus zu finden und dann dort limits und bursts zu setzen, auf kernel ebene
  - also das ist relativ gefährlich, gut überlegen, ob wir so etwas überhaupt wollen

---

## Agenda

- ![alt text](image.png)

## OSI Layer – do we really need to talk about OSI again?

- ![alt text](image-1.png)
- transport layer ist ip adresse und tcp oder udp drin
- alles auf layer 4 basiert auf ip adressen und port
- verschiedene LB aber verschiedenen layer

## DNS

- ![alt text](image-2.png)
- ist ein telefonbuch
- als mensch lesen sich ip adressen ganz schlecht
- verschiedene systeme mit verschiedene hirarchien
- skaliert so gross wie die welt ist
- caching ist essentiell wenn es um dns geht

## DNS (2)

- ![alt text](image-3.png)
- root server fragen, wo top level domain ist
- der weiss, wo die sind bsp. .ch
- 13 root server weltweit

## DNS in Kubernetes – remember?

- ![alt text](image-4.png)
- wenn bsp. <www.example.com> gesucht wird, in einem k8s cluster schaut er zuzerst die eigenen search an
- wenn er nicht dort drin ist, geht er auf nameserver aussserhalb
- search domains in k8s
- ndots:5 ->
- wenn wir wissen, die domain ist sowieso ausserhalb, dann einen punkt am schluss setzen, als fqdn quasi

## Kubernetes CNI and Routing are not built-in

- ![alt text](image-5.png)
- CNI sind keine standard komponenten
- die plattform bringt die mit
- installiert man nach
- ingress und service mesh wird heute angeschaut

## Kubernetes Networking

- ![alt text](image-6.png)
- standard cni von azure ausgestattet
- fazit:
  - connectivity thema ist nicht anders wie früher
  - einfacher für uns selber zu managen
  - wir haben kontrolle über traffic
  - shift left, komplexer für developer

## Loadbalancers – part 1: Traffic-Passing (In-Line) Load Balancers

- ![alt text](image-7.png)
- datenverkehr fliest durch das device durch
- kann anschauen, ssl terminieren, messen, modifizieren
- kann rate limiting machen, WAF rules oder network policies
- nachteil:
  - bottleneck

## Loadbalancers – part 2: Traffic-Directing (Non-In-Line) Load Balancers

- ![alt text](image-8.png)
- ist traffic director, non-line
- dieser loadbalancer, geht nicht über ihn, sondern direkt an ziel device

## Loadbalancers – Traffic passing

- ![alt text](image-9.png)

## Typical HA/DR architecture

- ![alt text](image-10.png)
- wie mam datacenter hochverfügbar macht
- mit dns loadbalancer

## DNS Loadbalancer

- ![alt text](image-11.png)
- für globales load balancing
- auch für cdn

## Bringing load to your application on K8s

- ![alt text](image-12.png)
- wie kommt traffic in cluster rein?

## Kubernetes Service Type LoadBalancer

- ![alt text](image-13.png)
- einfachstes beispiel:
  - layer 4 LB
  - damit die physichen nodes angesprochen werden, braucht es einen LB
  - in der cloud macht er TCP/IP
  - onprem selber bauen kann man SSL terminierung einbauen

## Kubernetes Service Type LoadBalancer (2)

- ![alt text](image-14.png)
- service von type LoadBalancer, wird einer gebaut
- ein svc type LB der hat eine external IP
- das problem:
  - public IP sind teuer

## Kubernetes ingress – the "old" way

- ![alt text](image-15.png)
- weil teuer und nicht os viele public IP hat man folgendes gemacht:
  - ingress
  - traffic läuft über ingress controller
  - ingress ist auf L7
  - der ingress controller steuer dann welcher pod etc
  - übersprüngliche variante in k8s

## Kubernetes ingress – the "old" way (2)

- ![alt text](image-16.png)
- wird langsam abgelöst
- als user zuerst public ip des LB
- dann auf ingress controller
- dann ingress svc und von dort dann steuern wohin, welche pods etc.

## Kubernetes ingress – the "old" way (3)

- ![alt text](image-17.png)
- wieso wird ingress abgelöst?
- primär ausgelegt für http und https
- es gibt aber viele weitere protokolle
- es kann konlfikte geben wenn zwei teams ingress lb machen

## Kubernetes - Gateway API

- ![alt text](image-18.png)
- neuer weg Gateway API
- mehr protokolle
- erweiterung wie rate limiting

## Kubernetes - Gateway API (2)

- ![alt text](image-19.png)
- clsuter admins, also neue hirarchie

## Kubernetes - Gateway API – Created by admins / developers

- ![alt text](image-20.png)
- welche hostname
- welche tls termination
- im namespace, kann entwickler eine neue route anlegen

## Gateway API Gateway or API Gateway

- ![alt text](image-21.png)
- dümmstes naming ist das

## Application Gateway / API Gateway

- ![alt text](image-22.png)
- API Gateway ist ein device dass oft vor einer App steht
  - für waf, rules, etc
- gateway API ist nicht das selbe

## So where is the difference

- ![alt text](image-23.png)
- gateway api ist mehr traffic steuern etc.
- api gateway ist ein echter gateway

## Mess or Mesh?

- ![alt text](image-24.png)
- jetzt autorisieren

## The way to a traditional service mesh (1)

- ![alt text](image-25.png)

## The way to a traditional service mesh (2)

- ![alt text](image-26.png)
- mit evolution ein flow control eingebaut
- svc a und svc b kann das verwenden
- also ausgelagert in library

## The way to a traditional service mesh (3)

- ![alt text](image-27.png)
- nicht nur connectivity von a nach b auslagern
- auch circuit breaker oder svc discovery auslagern

## The way to a traditional service mesh (4)

- ![alt text](image-28.png)

## The way to a traditional service mesh (5)

- ![alt text](image-29.png)
- solche annotations nicht in jedem code implementieren
- das möchte ich ausserhalb haben
- mit istio kann man das implementierne
- jede app die solche sache braucht (resilience pattern) auslagern

## The way to a traditional service mesh (6)

- ![alt text](image-30.png)
- mit sidecar möglich von istio
- ich kann sagen, in meinem ns soll jeder pod mit einem sidecar ausgestattet
- diesen sidecar kann ich dann konfigurieren

## Service Mesh architecture

- ![alt text](image-31.png)
- klassisches svc mesh

## Istio Service Mesh

- ![alt text](image-32.png)
- es gibt control flow
- data flow dann kommunikation zwischen zwei svc
- control plane sind crd

## Mesh comparison

- ![alt text](image-33.png)
- viele verschiedene arten von mesh
- svc mesh in k8s, meint man die analogie mit sidecars
- es gibt auch solche ohne sidecars

## Istio specifics

- ![alt text](image-34.png)

## The "new" way of Service Mesh – No side cars needed

- ![alt text](image-35.png)

## Playbook

- ![alt text](image-36.png)

---

# Assignement 12

- zuerst ein zertifikat machen
- mit openssl, ein self-signed und einer domain
- eine eigene domain von azure generieren lasse
- ein prefix rein machen
- istio ein vorinstallierter controller
- danach eine kind: HTTPRoute route konfigurieren
- gateway ist jetzt https gesichert
- token:
  - jwt token machen
  - ein authorizationpolicy anlegen von istio
  - durch istio mehr funktionalität für gateway
