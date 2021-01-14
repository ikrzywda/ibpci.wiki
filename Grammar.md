* **up\_case** = [A-Z] 
* **digit** = [0-9] 
* **low\_case** = [a-z]
* **number** = **digit** **digit*** 
* **var_id** = **up\_case** (**up\_case** | **digit** | **_**) 
* **method_id** = **low\_case** (**low\_case** | **up\_case** | **digit** | **_**)*  
* _stmt_ = **var_id** **=** _expr_ 
|| **method** **method_id** **(** _params?_ **)** _block_ **end** **method**  <br/>
|| **loop** **while** _expr_ _block_ **end** **loop** <br/>
|| **loop** **var_id** **from** _expr_ **to** _expr_ _block_ **end** **loop** <br/> 
|| **if** _expr_ **then** _block_ **end** **if** <br/>
|| **if** _expr_ **then** _block_ **else** _block_ **end** **if** <br/>
|| **if** _expr_ **then** _block_ (**else** **if** _block_)* (**else** _block_)? **end** **if** <br/>
|| **output** **(** _expr_ **)** <br/>
|| **input** **(** _expr_ **)** <br/>    
* _block_ = _stmt_ _stmt_* <br/> 
