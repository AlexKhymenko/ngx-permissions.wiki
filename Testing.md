This is draft for testing functionality

For better testing experience library provides with 2 predefined directives NgxPermissionsAllowStubDirective,
 NgxPermissionsRestrictStubDirective

NgxPermissionsAllowStubDirective will always resolve in true;
NgxPermissionsRestrictStubDirective will always resolve in false;

Just add NgxPermissionsAllowStubDirective or NgxPermissionsRestrictStubDirective to configureTestingModule

`        TestBed.configureTestingModule({declarations: [TestComp, NgxPermissionsAllowStubDirective]});`

Thats it.

Full Example of usage


```html describe('Permissions stub testing only original template', () => {
    @Component({selector: 'test-comp',
        template: '<ng-template [ngxPermissionsExcept]="'ADMIN'"><div>123</div></ng-template>'})
    class TestComp {
        data: any;
    }

    let fixture: any;
    let comp;
    beforeEach(() => {
        TestBed.configureTestingModule({declarations: [TestComp, NgxPermissionsAllowStubDirective]});
        fixture = TestBed.createComponent(TestComp);
        comp = fixture.componentInstance;
    });

    it ('Should show the component', fakeAsync(() => {
        detectChanges(fixture);
        let content = fixture.debugElement.nativeElement.querySelector('div');

        expect(content).toBeTruthy();
        expect(content.innerHTML).toEqual('123');
    }));
});

function detectChanges(fixture) {
    tick();
    fixture.detectChanges();
}
```
