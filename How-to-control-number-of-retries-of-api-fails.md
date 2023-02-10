Large number api call at same time, some backend might not able to handle it. In this situations, it is better to use number of retries to provide better experience.

to setup number tries, you can do following thing.
```
@app.get("/", response_class=HTMLResponse)
async def root(request: Request, res: Response):
    tr = templates.TemplateResponse("index.html", {"request": request})
    tr.set_cookie("retry_count", "5") # this will set retry count to be 5
    return tr
```