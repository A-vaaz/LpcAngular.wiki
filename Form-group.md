فرم ها
Reactive Approach: به عنوان فرم های مدل محور model-driven forms نیز شناخته می شوند. در فرم های واکنشی، بیشتر کارها در کلاس کامپوننت انجام می شود.
Template-driven Approach: فرم های مدل محور صرفاً به Template (قالب / الگو) بستگی دارند. از آن برای افزودن فرم های ورود ساده به یک برنامه وب استفاده می شود که فقط به الگو یا Template بستگی دارد.

هر دو روش بلوک های ساختاری مشترک از فرم های Angular را به اشتراک می گذارند و برای مدیریت ورودی کاربر و انجام کلیه کارهای ورود داده استفاده می شوند.
بلوک های ساختاری مشترک Angular Forms به صورت زیر است:
FormControl - قابلیت های اصلی کنترل فرم به صورت تکی.
FormGroup - مقادیر کنترل هر فرم را جمع می کند.
FormArray - گاهی نیاز داریم که یک یا ده یا صد عدد از فرم‌کنترل ها را درون یک آرایه‌ در اختیار داشته باشیم. مثلا فرض کنید می‌خواهیم یک دکمه به نام «افزودن تگ» در صفحه قرار دهیم تا با هر بار کلیک کردن روی آن یک فرم کنترل یا ورودی Input ارسال و ذخیره گردد. در این حالت باید از FormArrayها استفاده کنیم.
ControlValueAccessor - واسط (پل بین عناصر Angular Forms API و DOM).

NgTemplate
(https://www.roxo.ir/%D9%81%D8%B1%D9%85-ngform-angular-4/)
دستور ngModel که یک دستور ساختاری در انگولار است و باعث می‌شود ورودی‌های این فرم کنترل‌پذیر باشند و دستور name که به عنوان یک دستور بنیادی در زبان HTML می‌باشد و برای تعیین نام برای یک ورودی که دارای مقدار است مورد استفاده قرار می‌گیرد.

import {Component, ViewChild} from '@angular/core';
import {NgForm} from "@angular/forms";

@Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    styleUrls: ['./app.component.css']
})
export class AppComponent {
    @ViewChild('f') signupForm: NgForm; // == ارجاع به متغییر محلی در کد
    genders = ['مرد', 'زن']
    user ={
        username: '',
        email: '',
        secret: '',
        gender: ''
    }
    submitted= false;
    suggestUserName() {
        const suggestedName = 'Superuser';
        this.signupForm.form.patchValue({    // Patch بخشی از اطلاعات 
            userData:{
                username: suggestedName
            }
        })
    }
    onSubmit(){
        this.submitted = true;
        this.user.username = this.signupForm.value.userData.username;
        this.user.email = this.signupForm.value.userData.email;
        this.user.secret = this.signupForm.value.secret;
        this.user.gender = this.signupForm.value.gender;
        this.signupForm.reset();
    }
}
// template
<div class="container">
    <div class="row">
        <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
            <form (ngSubmit)="onSubmit()" #f="ngForm"> //==  تعریف یک نام برای دسترسی محلی
                <div id="user-data" ngModelGroup="userData" #userData="ngModelGroup">
                    <div class="form-group">
                        <label for="username">نام کاربری</label>
                        <input type="text" id="username" class="form-control" ngModel name="username"
                                Required >
                    </div>
                    <button class="btn btn-default" type="button" (click)="suggestUserName()">پیشنهاد نام کاربری</button>
                    <div class="form-group">
                        <label for="email">ایمیل</label>
                        <input type="email" id="email" class="form-control" ngModel name="email" required email #email="ngModel">
                        <span class="help-block" *ngIf="!email.valid && email.touched">لطفا آدرس ایمیل را به درستی وارد کنید</span>
                    </div>
                </div>
                <p *ngIf="!userData.valid && userData.touched">اطلاعات کاربری شما تکمیل نیست</p>
                <div class="form-group">
                    <label for="secret">سوال امنیتی</label>
                    <select id="secret" class="form-control" ngModel name="secret" required>
                        <option value="pet">نام اولین حیوان خانگی شما؟</option>
                        <option value="teacher">نام اولین معلم شما؟</option>
                    </select>
                </div>
                <div class="radio" *ngFor="let gender of genders">
                    <label>
                        <input type="radio" name="gender" [value]="gender" ngModel required >
                        {{ gender }}
                    </label>
                </div>
                <button class="btn btn-primary" type="submit" [disabled]="!f.valid" >ثبت</button>
            </form>
        </div>
    </div>
    <div class="row" *ngIf="submitted">
        <div class="col-xs-12">
            <h3>اطلاعات شما</h3>
            <p>نام کاربری: {{ user.username}}</p>
            <p>ایمیل: {{ user.email}}</p>
            <p>سوال امنیتی: {{ user.secret}}</p>
            <p>جنسیت: {{ user.gender}}</p>
        </div>
    </div>
</div>

Reactive
در کدنویسی فرم‌ها با رویکرد Reactive، اکثر دستورها سمت کامپوننت نوشته خواهد شد. این رویکرد به شما کمک می‌کند تا فرم‌هایی با پیچیدگی‌های خاص را به سادگی تولید کنید. کلاس FormGroup مشخص می‌کند که کدام اطلاعات از کنترلر فرم‌ها مدنظر ماست. در حالت کلی‌تر FormGroup به ویژگی‌ای نسبت داده می‌شود که شامل تمام فرم است.

import {Component, OnInit} from '@angular/core';
import {FormArray, FormControl, FormGroup, Validators} from "@angular/forms";

@Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {

    genders = ['مرد', 'زن'];
    signupForm: FormGroup;
    forbiddenUsername = ['roxo', 'admin']

    ngOnInit(){
        this.signupForm = new FormGroup({
            'userData' : new FormGroup({
                'username': new FormControl(null, [Validators.required, this.forbiddenName.bind(this)]),
                'email': new FormControl(null, [Validators.required, Validators.email])
            }),
            'gender': new FormControl('مرد'),
            'tags': new FormArray([])
        })
    }

    onSubmit(){
        console.log(this.signupForm);
    }
    onAddTag(){
        const control = new FormControl(null, Validators.required);
        (<FormArray>this.signupForm.get('tags')).push(control);
    }

    forbiddenName(control: FormControl): {[s: string]: boolean}{
        if(this.forbiddenUsername.indexOf(control.value) !== -1){
            return {'nameIsForbidden': true}
        }
        return {'nameIsForbidden': false}
    }
} import {Component, OnInit} from '@angular/core';
import {FormControl, FormGroup, Validators} from "@angular/forms";
 
@Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
 
    genders = ['مرد', 'زن'];
    signupForm: FormGroup;
 
    ngOnInit(){
        this.signupForm = new FormGroup({
            'username': new FormControl(null, Validators.required),
            'email': new FormControl(null, [Validators.required, Validators.email]),
            'gender': new FormControl('مرد'),
        })
    }
 
    onSubmit(){
        console.log(this.signupForm);
    }
}
// template
<div class="container">
  <div class="row">
    <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
      <form  [formGroup]="signupForm" (ngSubmit)="onSubmit()">
        <div formGroupName="userData">
            <div class="form-group">
                <label for="username">نام کاربری</label>
                <input type="text" id="username" formControlName="username" class="form-control">
            </div>
            <span class="help-block" *ngIf="!signupForm.get('userData.username').valid && signupForm.get('userData.username').touched">
            لطفا نام کاربری خود را وارد کنید.
        </span>
            <div class="form-group">
                <label for="email">ایمیل</label>
                <input type="text" id="email" formControlName="email" class="form-control">
            </div>
            <span class="help-block" *ngIf="!signupForm.get('userData.email').valid && signupForm.get('userData.email').touched">
            لطفا ایمیل خود را وارد کنید.
        </span>
        </div>
        <div class="radio" *ngFor="let gender of genders">
          <label>
            <input type="radio" formControlName="gender" [value]="gender">{{ gender }}
          </label>
        </div>
          <span class="help-block" *ngIf="!signupForm.valid && signupForm.touched">
            لطفا اطلاعات خود را به صورت کامل وارد کنید.
        </span>
          <div formArrayName="tags">
              <h4>تگ های شما</h4>
              <button class="btn btn-primary" (click)="onAddTag()" >افزودن تگ</button>
              <div class="form-group" *ngFor="let tagControl of signupForm.get('tags').controls; let i = index">
                  <input type="text" class="form-control" [formControlName]="i">
              </div>
          </div>
        <button class="btn btn-primary" type="submit">ثبت</button>
      </form>
    </div>
  </div>
</div>
برای نمایش خطاهای مختلف به ازای اعتبار سنجی های متفارت می توانید از کد زیر استفاده کنید:
<span class="help-block" *ngIf="!signupForm.get('userData.username').valid && signupForm.get('userData.username').touched">
	<span *ngIf="signupForm.get('userData.username').errors['nameIsForbidden']">!انتخاب این نام کاربری مجاز نیست</span>
	<span *ngIf="signupForm.get('userData.username').errors['required']">لطفا نام کاربری خود را وارد کنید.</span>
</span>
