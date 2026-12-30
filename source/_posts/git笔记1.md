---
title: "git笔记1"
date: "2024-10-30 18:09:57"
updated: "2024-10-30 18:10:00"
categories:
  - ["编程"]
tags: []
---

$ git config --global user.name "Your Name"
$ git config --global user.email "email@example.com"

<!-- more -->

系统级配置 git conifg --system  配置文件路径~/.gitconifg
用户级配置 git config --global  配置文件路githome/etc/gitconfig
仓库级配置 git config --local   配置文件路径gitrepo/.git/config
git config --list 看所有的设置
git push -u origin master 把本地库的所有内容推送到远程库
(由于远程库是空的，我们第一次推送master分支时，加上了-u参数，Git不但会把本地的master分支内容推送的远程新的master分支，还会把本地的master分支和远程的master分支关联起来，在以后的推送或者拉取时就可以简化命令。)
git push origin master 把本地master分支的最新修改推送至GitHub