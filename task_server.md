This is the part that manages the nodes and exposes a convinient REST API to manage tasks. It also collects basic function runtime stats and tries to predict how much processing time you need.

Everything below is outdated, for now, look at sources, I'll try to update wiki ASAP.

Example API call:

    POST myserver.com/user/request_answer

API looks like that:

    /user/
        Public API that will be exposed to users. Will require authentification soon (if you don't want everybody to use your workers).
    
        submit_task POST JSON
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
        
        request_answer GET
            Query args:
                id - the one you get from "/submit_task"
            Returns:
                {
                    "sucsess": <bool>,
                    "answer": <answer that some worker made>
                }

        estimate_time_left GET
            Returns:
                {
                    "sucsess": <bool>,
                    "time": <float>
                }
            Comment:
                `time` is in seconds that are needed to finish current task queue with one (average) processing core
    
    /admin/
        Commands for debugging, you probably won't need them. Will require authentification soon. 

        GET show_tasks
            Returns:
                JSON with list of all tasks

    /worker/
        These are methods that only workers should use. Will require authentification soon. 
    
        request_task GET
            Returns:
                {
                    "sucsess": <bool>,
                    "id": <some id>,
                    "task": <>
                }
    
        submit_answer POST
            Example input:
                {
                    "id": <id of the computed task>,
                    "answer": <stuff you want to return>
                }
            Returns:
                {
                    "sucsess": <bool>,
                }
