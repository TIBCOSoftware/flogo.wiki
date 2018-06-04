# Proposal for Go Application Api

The idea is to make it simple for a Go developer to code a flogo application. Given this, the goal is to:

* Simplify the programming interface.
* Ability to utilize existing triggers.
* Ability to attach simple action handlers as functions
* Still allow the use of existing Action (ability to execute and attach flows as resources


## Examples

Simple Application using REST trigger and function handler:
```go
func main() {

	app := flogo.NewApp()

	trg := app.NewTrigger(&rest.RestTrigger{}, map[string]interface{}{"port": 8080})
	trg.NewFuncHandler(map[string]interface{}{"method": "GET", "path": "/blah"}, LogMessage)

	e, err := flogo.NewEngine(app)

	if err != nil {
		logger.Error(err)
		return
	}

	engine.RunEngine(e)
}

func LogMessage(ctx context.Context, inputs map[string]*data.Attribute) (map[string]*data.Attribute, error) {
	logger.Infof("#v", inputs)
	return nil, nil
}
```

Running a flow:
```go
func main() {

	app := flogo.NewApp()

        //load flow as json.RawMessage
        app.AddResource("flow:myflow", flowJson)

	trg := app.NewTrigger(&rest.RestTrigger{}, map[string]interface{}{"port": 8080})

	h1 := trg.NewHandler(map[string]interface{}{"method": "GET", "path": "/blah"})
	a := h1.NewAction(&flow.FlowAction{}, map[string]interface{}{"flowURI": "res://flow:myflow"})
	a.SetInputMappings("in1='blah'", "in2=1")
	a.SetOutputMappings("out1='blah'", "out2=$.flowOut")
	
	e, err := flogo.NewEngine(app)

	if err != nil {
		logger.Error(err)
		return
	}

	engine.RunEngine(e)
}

```

Branch: https://github.com/TIBCOSoftware/flogo-lib/tree/go_api
