Welcome to the sdl-codes wiki!

2D 가속을 사용하지 않는 그리기 Method
---

    window = SDL_CreateWindow(title, x, y, w, h, flags);
    surface = SDL_GetWindowSurface(window);

    // window에 그리는 Method를 이곳에서 작성.

    SDL_UpdateWindowSurface(window);

- SDL_BlitSurface
- 

2D 가속을 사용하는 그리기 Method
---

