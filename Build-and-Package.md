## Manually Setting Up EclairJS Node
<a name="manual_setup"> </a>

1. Follow the instructions to build the [Eclair Nashorn Jar](https://github.com/EclairJS/eclairjs-nashorn/wikis/Building-from-Source)

2. Modify kernel.json and copy to appropriate location by following the section on [Setting Up Kernel Configuration for EclairJS](https://github.com/EclairJS/eclairjs-nashorn/wikis/Running-EclairJS-Nashorn-With-Jupyter-Notebooks#kernel_json) _Q: DOES THIS NEED TO BE DONE IF THEY ARE JUST USING JUPYTER GATEWAY??_

4. Follow the instructions to setup and run the <a href="#jupyter_gateway">Jupyter Gateway</a>

5. Run the following: 
 ```bash
 git clone git@github.com:cfa/eclair-node.git
 cd eclair-node
 npm install
 ```

8. To test EclairJS Node is running use: 
 ```bash
 node --harmony examples/rddtop10.js
 ```
   * you should see console output, and in the gateway process also
   * _show example of console output here_

### Setting Up the Jupyter Gateway
<a name="jupyter_gateway"> </a>

1. `git clone https://github.com/jupyter-incubator/kernel_gateway.git`

2. Follow instructions at https://github.com/jupyter-incubator/kernel_gateway  
   * You only need to follow what is under the **Try It** section
   * Make sure to "sudo pip install" (instead of "pip install")

3. To start the gateway run:
 ```bash
 jupyter kernelgateway
 ```