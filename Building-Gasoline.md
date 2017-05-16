Gasoline is pretty simple to compile.  All you need is a C compiler
(gcc/icc/clang/etc.), the [machine dependent
library](https://github.com/N-BodyShop/mdl), and the code for gasoline itself.

# Fetch Prerequisites
Gasoline and the mdl library are both hosted by the [N-Body
Shop](https://github.com/N-BodyShop) on github.  If you have a github account
with SSH keys enabled, you can fetch these repositories over `git+ssh`:

```
git clone https://github.com/N-BodyShop/mdl 
git clone https://github.com/N-BodyShop/gasoline
```
If you don't have a github account, or your SSH keys are not set up, you can use
HTTP to fetch the code.  Note that some HPC facilities will block HTTP/HTTPS in
their firewall rules, so if these fail with an HTTP 405 code (or other errors),
you may need to use SSH.

```
git clone https://github.com/N-BodyShop/mdl 
git clone https://github.com/N-BodyShop/gasoline
```

