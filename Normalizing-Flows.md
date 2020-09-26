# Overview:
- [video](https://www.youtube.com/watch?v=i7LjDvsLWCg)
# Nice Tutorial/blogs
- https://blog.evjang.com/2018/01/nf1.html
- https://blog.evjang.com/2018/01/nf2.html
- https://github.com/ericjang/normalizing-flows-tutorial
# A mature implementation
- https://github.com/LukasRinder/normalizing-flows
# Variational Inference with Normalizing flows
- https://arxiv.org/pdf/1505.05770.pdf
- for GWs: https://arxiv.org/abs/2008.03312
repository: https://github.com/stephengreen/lfi-gw
# Problem Statement (hands on PE):
You are given a line as data whose slope and intercept you don't know. The idea is to compute p(s,i|data).

- We know the equation of line, and it depends on 2 parametrised by slope and intercept.
- Construct a normalizing flow f(u|signal)= (s,i), u is a sample from 2d standard normal.
- p(s), p(i) -> construct line(1d) -> (add gaussian noise) -> signals
- minimimise L = - \int ds p(signals) \int d [s,i] p(s,i|signal)log q(s,i|signal)
- ref: https://docs.google.com/presentation/d/1UfGzy-rRdFaWczoVGS74aKKoXJdVRisbH3cIRxBpkgA/edit?usp=sharing