## 如何支持ngModel绑定?

需要实现`ControlValueAccessor`接口，对应四个方法
```ts
//Set touched on blur
    onBlur() {
        this.onTouchedCallback();
    }

    //From ControlValueAccessor interface
    writeValue(value: any) {
        // debugger;
        if (value !== this.innerValue) {
            this.innerValue = value;
        }
    }

    //From ControlValueAccessor interface
    registerOnChange(fn: any) {
        this.onChangeCallback = fn;
    }

    //From ControlValueAccessor interface
    registerOnTouched(fn: any) {
        this.onTouchedCallback = fn;
    }
```
其中的`writeValue`方法，会在你通过ngModel设置值的时候，触发`writeValue`方法。  
入参就是ngModel绑定传递来的值，无论是字符串，还是动态变量的值。

## get和set方法
实现自定义控件的时候,我们会在html绑定一些属性，比如`value1`,`value2`.
```html
 template: `<div class="form-group">
                    <label><ng-content></ng-content>
                        <input [(ngModel)]="value1"  
                                class="form-control" 
                                (blur)="onBlur()" >
                         <input [(ngModel)]="value2"  
                                class="form-control" 
                                (blur)="onBlur()" >
                    </label>
                </div>`
```

那么对应的get和set方法如下：  

1、你在界面上输入的时候，会触发对应的set方法，界面上内容回显的时候会调用get方法。

```ts
 // get accessor
    get value1(): any {
        return this.innerValue;
    };

    //set accessor including call the onchange callback
    set value1(v: any) {
        if (v !== this.innerValue) {
            this.innerValue = v;
            this.onChangeCallback(v);
        }
    }

    // get accessor
    get value2(): any {
        return this.innerValue;
    };

    //set accessor including call the onchange callback
    set value2(v: any) {
        if (v !== this.innerValue) {
            this.innerValue = v;
            this.onChangeCallback(v);
        }
    }
```

2、发现下面的场景也会触发对应的set方法
```ts
export class CustomCounterComponent {

    counterValue = 0;
    @Output() counter11Change = new EventEmitter();
  
    @Input()
    get counter11() { 
        return this.counterValue;
    }

    set counter11(val) {
        this.counterValue = val;
        this.counter11Change.emit(this.counterValue);
    }

    decrement() {
        this.counter11--;    // <==这里的修改也会触发set方法!!!
    }

    increment() {
        this.counter11++;    // <==这里的修改也会触发set方法!!!
    }
}
```



