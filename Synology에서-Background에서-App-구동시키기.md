어느정도 만들었다면 물론 작동시켜서 많은 사람들한테 자랑하고 다니고 싶은데, 문제점이 하나 있을 것이다. 일반적으로 백그라운드 작업 명령어인 `&`을 붙여서 작동시키고 싶어도, 작동하지 않을 것이다. 왜냐하면 Synology의 시그널이 앱을 죽일 것이기 때문이다.

답은 나와 있다. Signal Handler를 만들어 몇몇 System Call에 대한 Handler를 만들어 아무 작동도 하지 않게 만들면 된다.
다음은 예제이다 : 
```
def signal_handler(sig, frame):
    return


signal.signal(signal.SIGTERM, signal_handler)
signal.signal(signal.SIGABRT, signal_handler)
signal.signal(signal.SIGSEGV, signal_handler)
signal.signal(signal.SIGHUP, signal_handler)
```

마지막으로 실행 시 -no--reload option을 붙여 실행시키면 된다.