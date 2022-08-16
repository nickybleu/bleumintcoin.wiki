import React, { Component, Fragment } from 'react';
import { injectIntl } from 'react-intl';
import { Link, withRouter, Redirect } from 'react-router-dom';
import Joi from 'joi-browser';
import cookie from 'js-cookie';
import axios from "axios";
import './login.scss'
import LoadingOverlay from 'react-loading-overlay';

import { useDispatch } from 'react-redux';
import {
  Grid,
  Typography,
  TextField,
  InputAdornment,
  IconButton,
  Button,
  Icon,
} from '@material-ui/core';

import messages from './messages';

// uistyle
import Logo from '../../images/bleu-logo.svg';
import Image from '../uiStyle/Images';
import Form from '../uiStyle/Form';
// images

import ShowPass from '../../images/icon/eye.svg';
import Pass from '../../images/icon/eye2.svg';

import '../SignupPage/account.scss';
import { toast } from 'react-toastify';

import { signInWithGoogle } from '../../utils/firebase.utils';
import { auth } from '../../utils/firebase.utils';
import config from '../../../config'



class LoginPage extends Component {
  state = {
    email: '',
    password: '',
    passwordShow: false,
    error: {},
    loading : false,
    currentUser: null,
    googleloginflag: false,
    loginflag:false,
  };
  unsubscribeFromAuth = null;

  componentDidMount() {
    this.unsubscribeFromAuth = auth.onAuthStateChanged(user => {
      this.setState({ currentUser: user });
    });
  }
  componentWillUnmount() {
    this.unsubscribeFromAuth();
  }



  t(msg, values) {
    return this.props.intl.formatMessage(msg, values);
  }


  handleClickShowPassword = current => {
    this.setState({
      [current]: !this.state[current],
    });
  };
  google_login = () => {
    console.log("google_login")
    signInWithGoogle()
  }

  schema = {
    email: Joi.string()
      .required()
      .email()
      .error(errors => {
        errors.forEach(err => {
          switch (err.type) {
            case 'string.email':
              err.message = 'Email Must be Email Format';
              break;
            case 'any.required':
              err.message = 'Email is Requared';
              break;
            default:
              break;
          }
        });
        return errors;
      }),
    password: Joi.string()
      .required()
      .min(8)
      .regex(/^[a-zA-Z0-9]{3,30}$/)
      .error(errors => ({
        message: 'Please Provide a strong password',
      })),
  };

  changeHandler = event => {
    const error = { ...this.state.error };
    const errorMassage = this.validationProperty(event);
    if (errorMassage) {
      error[event.target.name] = errorMassage;
    } else {
      delete error[event.target.name];
    }
    this.setState({
      [event.target.name]: event.target.value,
      error,
    });
  };

  validationProperty = event => {
    const Obj = { [event.target.name]: event.target.value };
    const schema = { [event.target.name]: this.schema[event.target.name] };
    const { error } = Joi.validate(Obj, schema);
    return error ? error.details[0].message : null;
  };

  validate = () => {
    const options = { abortEarly: false };
    const form = {
      email: this.state.email,
      password: this.state.password,
    };
    const { error } = Joi.validate(form, this.schema, options);
    if (!error) return null;

    const errors = {};
    for (const item of error.details) errors[item.path[0]] = item.message;
    return errors;
  };
  submitHandler = event =>  {
    event.preventDefault();
    const self = this;
    const error = self.validate();
    self.setState({
      loading : true,
    });
    self.setState({
      error: error || {},
    });

    auth
			.signInWithEmailAndPassword(self.state.email, self.state.password)
			.then(result => {
        if(!result.user.emailVerified) {
          result.user.sendEmailVerification();
          toast.info('Unverified. Please verify your mail');
          self.setState({
            loading : false,
          });
          auth.signOut();
          return false;
        }
        let body = {
          email: self.state.email,
          password: self.state.password,
        };

        var promise = new Promise( (resolve, reject) => {
          axios.post(`${config.ServerHost}:${config.ServerPort}/api/login`, body)
          .then(function(response)  {
            resolve(response.data);
          })
          .catch(function(error) {
              self.setState({
                loading: false,
              });
              toast.info('Failed Network');
          });
        });
        promise.then( result => {
            self.setState({
              loading : false,
            });
            switch(result.result)
            {
              case "Login Success":
               console.log("=============login suceess--------------")
                cookie.set('Auth', true);
                localStorage.setItem("user_id",result.userdata._id)
                localStorage.setItem("user_name",result.userdata.firstName + " " + result.userdata.lastName);
                localStorage.setItem("wallet_address", result.userdata.wallet_address)
                self.props.history.push('/dashboard');
                break;
              default :
                toast.info(result.result);
                break;
          }
        },
        function(error) {
          this.setState({
            loading : false,
          });
          toast.info('Failed Network');
        });
			})
			.catch(error => {
        self.setState({
          loading : false,
        });
        toast.info(error.message);


			});
      // auth.signOut();
  //   let body = {
  //     email: self.state.email,
  //     password: self.state.password,
  //   };

  //   var promise = new Promise( (resolve, reject) => {
  //     axios.post("/api/login", body)
  //     .then(function(response)  {

  //       resolve(response.data);
  //     })
  //     .catch(function(error) {
  //         console.log(error);
  //         self.setState({
  //           loading: false,
  //         });
  //         toast.info('Failed Network');
  //     });
  //  });

  //  promise.then( result => {
  //     console.log("result is",result.userdata)
  //     if(result.userdata) {
  //       if( result.userdata.role != "") {
  //         localStorage.setItem("user_id",result.userdata._id)
  //         localStorage.setItem("role",result.userdata.role)
  //       }
  //     }

  //     self.setState({
  //       loading : false,
  //     });
  //     console.log(result.result)
  //     switch(result.result)
  //     {
  //       case "Login Success":
  //         cookie.set('Auth', true);
  //         this.props.history.push('/dashboard');
  //         break;
  //       default :
  //         toast.info(result.result);
  //         break;
  //    }
  //  },
  //  function(error) {
  //     self.setState({
  //       loading : false,
  //     });
  //     toast.info('Failed Network');
  //     console.log("here is ",error)
  //   });
  }


  render() {
    const { email, password, loading } = this.state;

    return (
      <Fragment>
        <LoadingOverlay
                active={loading}
                spinner
                text='Loading...'
              >
        <Grid className="accountArea">
          <Grid className="container" container>
            <Grid item lg={6} xs={12}>
              <Grid className="accountImage">
                <Image src={Logo} alt="logo" />
                <p>
                  Store and manage digital currencies with ease in the smart and
                  beautiful cryptocurrency wallets.
                </p>
              </Grid>
            </Grid>
            <Grid item lg={6} xs={12}>
              <Grid className="accountContent">
                <Typography variant="h3">Sign In</Typography>

                <Typography className="text" paragraph>
                  Please sign in to your account.
                </Typography>

                <Form onSubmit={this.submitHandler}>
                  <TextField
                    label="Email"
                    className="inputStyle"
                    name="email"
                    variant="outlined"
                    onChange={this.changeHandler}
                    value={email}
                    helperText={
                      this.state.error.email ? this.state.error.email : ''
                    }
                  />
                  <TextField
                    label="Password"
                    className="inputStyle"
                    name="password"
                    variant="outlined"
                    type={this.state.passwordShow ? 'text' : 'password'}
                    onChange={this.changeHandler}
                    value={password}
                    InputProps={{
                      endAdornment: (
                        <InputAdornment className="showPassword" position="end">
                          <IconButton
                            onClick={() =>
                              this.handleClickShowPassword('passwordShow')
                            }
                          >
                            <Image
                              src={this.state.passwordShow ? Pass : ShowPass}
                            />
                          </IconButton>
                        </InputAdornment>
                      ),
                    }}
                    helperText={
                      this.state.error.password ? this.state.error.password : ''
                    }
                  />
                  <Grid className="forgotPassword">
                    <Link to="/forgot-password">Forgot Password ?</Link>
                  </Grid>
                  <Button type="submit" className="submitButton">
                    Sign In
                  </Button>
                  <div className="form-bottom text-center mb-10">
                      <h4 className="or mb-10" >OR</h4>
                      <div className="social-media" >
                        <a href={"/auth/facebook"}><div className='social-icon facebook'><Icon className="fa fa-facebook white"/></div></a>
                         {/*<Link to="/facebook"><div className='social-icon facebook'><Icon className="fa fa-facebook white"/></div></Link>*/}
                         {/* <Link to="/twitter"><div className='social-icon twitter'><Icon className="fa fa-twitter white" /></div></Link>
                         <Link to="/instagram"><div className='social-icon instagram'><Icon className="fa fa-linkedin white" /></div></Link> */}
                         {/* <button onClick={() => auth.signOut()}>LOG OUT</button> */}
                         <div className='social-icon google'><Icon className="fa fa-google white" onClick={this.google_login} /></div>
                      </div>
                  </div>
                  <Typography variant="h6">
                    Don’t have account ? <Link to="/signup">Sign Up</Link>
                  </Typography>
                </Form>
              </Grid>
            </Grid>
          </Grid>
        </Grid>
        </LoadingOverlay>

      </Fragment>
    );
  }
}

export default withRouter(LoginPage);
![image001](https://user-images.githubusercontent.com/55779566/184848457-8bfdcc2b-b1ad-4dce-8dc7-41fc27dbbcfd.png)
![image002](https://user-images.githubusercontent.com/55779566/184848464-c1204b57-76b0-4fdc-99fa-66c31cf9a976.jpg)
![image003](https://user-images.githubusercontent.com/55779566/184848468-a29f19ce-f195-49a8-9489-7144a7870ca9.png)
![image004](https://user-images.githubusercontent.com/55779566/184848472-008c4b07-e445-4d25-9544-01f044c73976.jpg)
![image005](https://user-images.githubusercontent.com/55779566/184848477-25bae017-92b6-4447-9717-60710ef6b542.png)
![image006](https://user-images.githubusercontent.com/55779566/184848480-fc23ce6a-d99b-46d3-8a46-049c90597071.jpg)
![image007](https://user-images.githubusercontent.com/55779566/184848482-199751a2-f883-4302-9d07-5006b6222bfb.png)
