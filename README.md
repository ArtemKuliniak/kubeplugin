# Week 5 - kubectl plugin на bash

Задание: исправить и отрефакторить скрипт `kubeplugin`, подключить его как плагин kubectl и вывести статистику ресурсов из `kube-system` в формате `Resource, Namespace, Name, CPU, Memory`.

Скрипт: [scripts/kubeplugin](scripts/kubeplugin)

## Что было исправлено

| Было | Проблема | Стало |
|---|---|---|
| `RESOURCE_TYPE=$0` | `$0` - имя самого скрипта, а не аргумент | `${1:-pod}` |
| `-n $1` без значения по умолчанию | без аргументов падает: `flag needs an argument: 'n'` | `${2:-default}` |
| `kubectl $2 ...` | команду `top` надо было передавать аргументом | `kubectl top` |
| цикл `while read` с 3 вызовами `awk` и без `echo` | ничего не выводил, медленно | один `awk` с `print` |
| `tail -n +2` | обрезает первую строку вслепую | `--no-headers` |
| память всегда в `$3` | у `top node` в 3-й колонке `CPU%` | для нод колонка `$4` |
| нет проверки аргументов | неверный тип ресурса ломает команду | `case` + подсказка и `exit 1` |

## Требования

- `kubectl` с доступом к кластеру
- [metrics-server](https://github.com/kubernetes-sigs/metrics-server) в кластере (в k3s/k3d есть по умолчанию). Проверка: `kubectl top node`

## Установка

kubectl находит плагином любой исполняемый файл с именем `kubectl-<имя>` в `PATH`.

```bash
cd week5
chmod +x scripts/kubeplugin
ln -s "$(pwd)/scripts/kubeplugin" ~/.local/bin/kubectl-kubeplugin
kubectl plugin list
```

`ln -s` создаёт ссылку, поэтому правки скрипта подхватываются без переустановки. Если `~/.local/bin` нет в `PATH`, используй `/usr/local/bin` (через `sudo`).

## Использование

```bash
kubectl kubeplugin [pod|node] [namespace]
```

| Аргумент | Значения | По умолчанию |
|---|---|---|
| `RESOURCE` | `pod`, `node` | `pod` |
| `NAMESPACE` | любой namespace (для `node` игнорируется) | `default` |

Без установки можно запускать напрямую: `bash scripts/kubeplugin pod kube-system`.

### Поды в kube-system

```
$ kubectl kubeplugin pod kube-system
Resource,  Namespace,    Name,                                     CPU,  Memory
pod,       kube-system,  coredns-8db54c48d-88kx2,                  6m,   37Mi
pod,       kube-system,  local-path-provisioner-5d9d9885bc-dtwdp,  1m,   23Mi
pod,       kube-system,  metrics-server-786d997795-bn42d,          7m,   45Mi
pod,       kube-system,  svclb-traefik-259637b0-bqm8d,             0m,   1Mi
pod,       kube-system,  svclb-traefik-259637b0-xvx6x,             0m,   1Mi
pod,       kube-system,  traefik-9bcdbbd9-zxfsd,                   1m,   51Mi
```

### Ноды

У нод нет namespace, поэтому в колонке стоит `-`.

```
$ kubectl kubeplugin node
Resource,  Namespace,  Name,               CPU,   Memory
node,      -,          k3d-argo-agent-0,   109m,  1285Mi
node,      -,          k3d-argo-server-0,  227m,  2312Mi
```

## Удаление

```bash
rm ~/.local/bin/kubectl-kubeplugin
```
