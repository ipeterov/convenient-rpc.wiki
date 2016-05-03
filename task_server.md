This is the part that manages the nodes and exposes a convinient REST API to manage tasks. It also collects basic function runtime stats and tries to predict how much processing time you need.

API looks like that:
    
    /user/submit_tasks POST JSON
        Example input:
            {
                "package": "my_package",
                "function": "foo",
                "args": [42, 1],
                "kwargs": {
                    "bar": true,
                    "spam": false
                }
            }
        Returns:
            {
                "sucsess": <bool>,
                "id": <id of the new task>
            }
        Comment:
            You must specify the `function` argument, others are optional.
        
    /user/request_answers POST JSON
        Example input 1:
            {
                "ids": [
                    "aee69d41-667c-4c6a-b992-b175ea471443",
                    "61fa733c-4b37-4b80-a7d4-c59e16c5d8b5",
                    ...
                ]
            }
        Returns:
            {
                "sucsess": <bool>,
                "answers": [<answer>, ...]
            }
        Comment:
            It's the first way you can use this endpoint - you get the answers when all of them are ready.

        Example input 2:
            {
                "ids": [
                    ...
                ],
                "start_stream": True,
                "unordered": True
            }
        Returns:
            {
                "sucsess": <bool>,
                "stream_id": <stream_id that you can use in /user/request_from_stream>
            }
        Comment:
            The second way is using "start_stream". It allows you to grab answers as they are made.
            To do so, you will have to make many requests to /user/request_from_stream endpoint.

    /user/request_from_stream POST JSON
        Example input:
            {
                "stream_id": "314a733c-2b37-1b07-a7un-759e16cnd8s5"
            }
        Returns:
            {
                "sucsess": <bool>,
                "last": <bool>,
                "answers": [<answer>, ...]
            }  
        Comment:
            It returns all the answers that are ready by the time you make a request.
            The suggested way of using this function is in a loop that makes requests
            to this endpoint as frequent as it can, uses the answers, and if last == true,
            which means there will be no more answers, quits.

    /user/estimate_time_left GET
        Returns:
            {
                "sucsess": <bool>,
                "time": <float>
            }
        Comment:
            `time` is in seconds that are needed to finish current task queue with one (average)
            processing core.
    
    /user/show_tasks GET
        Returns:
            JSON with list of all tasks
    
    /worker/request_task GET
        Returns:
            {
                "sucsess": <bool>,
                "id": <some id>,
                "task": <dict describing task>
            }
    
    /worker/submit_answer POST
        Example input:
            {
                "id": <id of the computed task>,
                "answer": <stuff you want to return>
            }
        Returns:
            {
                "sucsess": <bool>,
            }
