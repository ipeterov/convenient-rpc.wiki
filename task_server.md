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
            Example input:
                {
                    "ids": [
                        "aee69d41-667c-4c6a-b992-b175ea471443",
                        "61fa733c-4b37-4b80-a7d4-c59e16c5d8b5",
                        "b447b9bb-2449-489a-a5d0-b6907f7459eb",
                        "c1bcdda2-80a5-465d-b767-90595c7f692a",
                        "0d40522d-552f-4561-ad98-7cdc96b7e22c"
                    ]
                }
            Returns:
                {
                    "sucsess": <bool>,
                    "answers": [<answer>, ...]
                }

    /user/estimate_time_left GET
            Returns:
                {
                    "sucsess": <bool>,
                    "time": <float>
                }
            Comment:
                `time` is in seconds that are needed to finish current task queue with one (average) processing core
    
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
