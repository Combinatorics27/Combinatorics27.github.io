---
title: "til: the power of two choices"
date: 2026-12-23
categories: til
---

[the power of two choices](https://www.eecs.harvard.edu/~michaelm/postscripts/handbook2001.pdf) is a simple load balancing strategy. imagine you run a e-commerce website. you have multiple servers and you want to direct each incoming customer to one of the servers. the aim is to minimise the maximum number of customers on a single server. 

we need a strategy/algorithm for assigning incoming customers to servers. the first naive solution is to assign them sequentially. first customer to first server, second to second and then cycle back to server 1. 

the other strategy is to assign customers to servers randomly. 

it turns out a very efficient strategy is what's called the power of two choices. for each incoming customer, you select two different servers at random. then you direct the customer to the one which has less traffic. 
