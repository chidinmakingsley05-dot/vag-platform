# 🎯 ALL CODES IN ONE PLACE

Copy-paste each section into the right file. Done!

---

# FILE 1: src/App.js
# Copy everything below and paste it into src/App.js

import React, { useState, useEffect } from 'react';
import { LineChart, Line, BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer, ComposedChart } from 'recharts';
import { initializeApp } from 'firebase/app';
import { getAuth, createUserWithEmailAndPassword, signInWithEmailAndPassword, signOut, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, collection, onSnapshot, query, orderBy, addDoc, updateDoc, doc, where, getDocs, increment } from 'firebase/firestore';

// ✅ FIREBASE CONFIG FROM ENVIRONMENT VARIABLES
const firebaseConfig = {
  apiKey: process.env.REACT_APP_FIREBASE_API_KEY,
  authDomain: process.env.REACT_APP_FIREBASE_AUTH_DOMAIN,
  projectId: process.env.REACT_APP_FIREBASE_PROJECT_ID,
  storageBucket: process.env.REACT_APP_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: process.env.REACT_APP_FIREBASE_MESSAGING_SENDER_ID,
  appId: process.env.REACT_APP_FIREBASE_APP_ID
};

// Initialize Firebase
let app, auth, db;
try {
  app = initializeApp(firebaseConfig);
  auth = getAuth(app);
  db = getFirestore(app);
  console.log('✅ Firebase initialized successfully');
} catch (error) {
  console.error("❌ Firebase initialization error:", error);
}

const VAGPlatformFirebase = () => {
  const [currentUser, setCurrentUser] = useState(null);
  const [showLogin, setShowLogin] = useState(true);
  const [showSignup, setShowSignup] = useState(false);
  const [currentPage, setCurrentPage] = useState('dashboard');
  const [loading, setLoading] = useState(true);

  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [linkedInName, setLinkedInName] = useState('');
  const [birthday, setBirthday] = useState('');
  const [profileBio, setProfileBio] = useState('');
  const [profileImagePreview, setProfileImagePreview] = useState('');

  const [users, setUsers] = useState([]);
  const [posts, setPosts] = useState([]);
  const [messages, setMessages] = useState([]);
  const [linkedInMetrics, setLinkedInMetrics] = useState([]);
  const [newMessage, setNewMessage] = useState('');
  const [error, setError] = useState('');
  const [newPostLink, setNewPostLink] = useState('');

  const [metricsForm, setMetricsForm] = useState({
    impressions: '',
    profileViews: '',
    followers: ''
  });

  useEffect(() => {
    if (!auth) {
      setError('Firebase not configured. Check your environment variables.');
      setLoading(false);
      return;
    }

    const unsubscribe = onAuthStateChanged(auth, async (firebaseUser) => {
      if (firebaseUser) {
        const usersRef = collection(db, 'users');
        const q = query(usersRef, where('uid', '==', firebaseUser.uid));
        const snapshot = await getDocs(q);
        
        if (!snapshot.empty) {
          const userData = snapshot.docs[0].data();
          setCurrentUser({
            uid: firebaseUser.uid,
            email: firebaseUser.email,
            ...userData
          });
          setShowLogin(false);
        }
      } else {
        setCurrentUser(null);
        setShowLogin(true);
      }
      setLoading(false);
    });

    return unsubscribe;
  }, []);

  useEffect(() => {
    if (!db) return;
    const unsubscribe = onSnapshot(collection(db, 'users'), (snapshot) => {
      setUsers(snapshot.docs.map(doc => ({
        uid: doc.data().uid,
        ...doc.data()
      })));
    });
    return unsubscribe;
  }, []);

  useEffect(() => {
    if (!db) return;
    const postsRef = collection(db, 'posts');
    const q = query(postsRef, orderBy('createdAt', 'desc'));
    const unsubscribe = onSnapshot(q, (snapshot) => {
      setPosts(snapshot.docs.map(doc => ({
        id: doc.id,
        ...doc.data()
      })));
    });
    return unsubscribe;
  }, []);

  useEffect(() => {
    if (!db) return;
    const messagesRef = collection(db, 'messages');
    const q = query(messagesRef, orderBy('timestamp', 'asc'));
    const unsubscribe = onSnapshot(q, (snapshot) => {
      setMessages(snapshot.docs.map(doc => ({
        id: doc.id,
        ...doc.data()
      })));
    });
    return unsubscribe;
  }, []);

  useEffect(() => {
    if (!db || !currentUser) return;
    const metricsRef = collection(db, 'metrics');
    const q = query(metricsRef, where('uid', '==', currentUser.uid), orderBy('date', 'asc'));
    const unsubscribe = onSnapshot(q, (snapshot) => {
      setLinkedInMetrics(snapshot.docs.map(doc => ({
        id: doc.id,
        ...doc.data()
      })));
    });
    return unsubscribe;
  }, [currentUser]);

  const getBadge = (postCount) => {
    const badges = {
      novice: { name: 'Novice', icon: '🏅', color: '#A9A9A9', trophy: '🏅' },
      risingStar: { name: 'Rising Star', icon: '⭐', color: '#FF69B4', trophy: '🎖️' },
      leader: { name: 'Leader', icon: '📈', color: '#228B22', trophy: '🏆' },
      master: { name: 'Master', icon: '👑', color: '#FF6347', trophy: '👑' },
      professional: { name: 'Professional', icon: '💼', color: '#FFD700', trophy: '🥇' },
      diamond: { name: 'Diamond', icon: '💠', color: '#4169E1', trophy: '🥈' },
      blackDiamond: { name: 'Black Diamond', icon: '💎', color: '#1a1a1a', trophy: '🥉' }
    };

    if (postCount >= 1500) return badges.blackDiamond;
    if (postCount >= 500) return badges.diamond;
    if (postCount >= 200) return badges.professional;
    if (postCount >= 100) return badges.master;
    if (postCount >= 50) return badges.leader;
    if (postCount >= 25) return badges.risingStar;
    return badges.novice;
  };

  const validateEmail = (email) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  const validatePassword = (password) => password.length >= 6;

  const handleSignup = async () => {
    setError('');
    if (!email || !password || !linkedInName || !birthday) {
      setError('Please fill in all required fields');
      return;
    }
    if (!validateEmail(email)) {
      setError('Invalid email format');
      return;
    }
    if (!validatePassword(password)) {
      setError('Password must be at least 6 characters');
      return;
    }

    try {
      const userCredential = await createUserWithEmailAndPassword(auth, email, password);
      await addDoc(collection(db, 'users'), {
        uid: userCredential.user.uid,
        email: email,
        linkedInName: linkedInName,
        birthday: birthday,
        profileBio: profileBio || 'LinkedIn Growth Enthusiast',
        profileImage: profileImagePreview || `https://api.dicebear.com/7.x/avataaars/svg?seed=${linkedInName}`,
        createdAt: new Date().toISOString(),
        points: 0,
        postSlots: 5,
        totalPosts: 0,
        monthlyMetrics: { likes: 0, comments: 0, reposts: 0, points: 0 },
        annualMetrics: { likes: 0, comments: 0, reposts: 0, points: 0 },
      });

      setEmail('');
      setPassword('');
      setLinkedInName('');
      setBirthday('');
      setProfileBio('');
      setProfileImagePreview('');
      setShowSignup(false);
    } catch (error) {
      setError(error.message);
    }
  };

  const handleLogin = async () => {
    setError('');
    if (!email || !password) {
      setError('Please enter email and password');
      return;
    }
    try {
      await signInWithEmailAndPassword(auth, email, password);
      setEmail('');
      setPassword('');
    } catch (error) {
      setError('Invalid email or password');
    }
  };

  const handleLogout = async () => {
    await signOut(auth);
  };

  const handleImageUpload = (e) => {
    const file = e.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onloadend = () => {
        setProfileImagePreview(reader.result);
      };
      reader.readAsDataURL(file);
    }
  };

  const getPostingStreak = (userId) => {
    const userPosts = posts
      .filter(p => p.uid === userId)
      .sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));

    if (userPosts.length === 0) return 0;

    let streak = 1;
    for (let i = 0; i < userPosts.length - 1; i++) {
      const current = new Date(userPosts[i].createdAt);
      const next = new Date(userPosts[i + 1].createdAt);
      const hoursDiff = (current - next) / (1000 * 60 * 60);

      if (hoursDiff >= 24 && hoursDiff <= 48) {
        streak++;
      } else {
        break;
      }
    }

    return streak;
  };

  const handleCreatePost = async () => {
    if (!newPostLink.trim()) {
      setError('Please enter a LinkedIn post link');
      return;
    }

    if (currentUser.postSlots <= 0 && currentUser.points < 10) {
      setError('You need 10 points or available post slots');
      return;
    }

    try {
      const newPost = {
        uid: currentUser.uid,
        linkedInName: currentUser.linkedInName,
        profileImage: currentUser.profileImage,
        linkedInLink: newPostLink,
        createdAt: new Date().toISOString(),
        interactions: { likes: 0, comments: 0, reposts: 0 },
        interactedBy: [],
      };

      await addDoc(collection(db, 'posts'), newPost);

      const userRef = doc(db, 'users', currentUser.uid);
      let updateData = { totalPosts: increment(1) };

      if (currentUser.postSlots > 0) {
        updateData.postSlots = increment(-1);
      } else {
        updateData.points = increment(-10);
      }

      await updateDoc(userRef, updateData);

      setNewPostLink('');
      setError('');
    } catch (error) {
      setError(error.message);
    }
  };

  const handlePostInteraction = async (postId, interactionType) => {
    const post = posts.find(p => p.id === postId);
    if (!post) return;

    const alreadyInteracted = post.interactedBy?.some(
      i => i.uid === currentUser.uid && i.type === interactionType
    );

    if (alreadyInteracted) {
      setError(`You've already ${interactionType}ed this post`);
      return;
    }

    try {
      const points = interactionType === 'like' ? 2 : 4;
      const keyMap = { 'like': 'likes', 'comment': 'comments', 'repost': 'reposts' };
      const key = keyMap[interactionType];

      const postRef = doc(db, 'posts', postId);
      await updateDoc(postRef, {
        [`interactions.${key}`]: increment(1),
        interactedBy: [...(post.interactedBy || []), {
          uid: currentUser.uid,
          linkedInName: currentUser.linkedInName,
          type: interactionType,
          timestamp: new Date().toISOString(),
        }]
      });

      const userRef = doc(db, 'users', currentUser.uid);
      await updateDoc(userRef, {
        points: increment(points),
        [`monthlyMetrics.${key}`]: increment(1),
        [`monthlyMetrics.points`]: increment(points),
        [`annualMetrics.${key}`]: increment(1),
        [`annualMetrics.points`]: increment(points),
      });

      setError('');
    } catch (error) {
      setError(error.message);
    }
  };

  const handleAddMetric = async () => {
    if (!metricsForm.impressions || !metricsForm.profileViews || !metricsForm.followers) {
      setError('Please fill in all metrics');
      return;
    }

    try {
      await addDoc(collection(db, 'metrics'), {
        uid: currentUser.uid,
        date: new Date().toISOString(),
        impressions: parseInt(metricsForm.impressions),
        profileViews: parseInt(metricsForm.profileViews),
        followers: parseInt(metricsForm.followers),
      });

      setMetricsForm({ impressions: '', profileViews: '', followers: '' });
      setError('');
    } catch (error) {
      setError(error.message);
    }
  };

  const getMonthlyMetrics = () => {
    const monthlyData = {};

    linkedInMetrics.forEach(metric => {
      const date = new Date(metric.date);
      const monthKey = `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}`;
      
      if (!monthlyData[monthKey]) {
        monthlyData[monthKey] = { 
          month: date.toLocaleDateString('en-US', { month: 'short', year: '2-digit' }),
          avgImpressions: 0, 
          avgViews: 0, 
          avgFollowers: 0,
          count: 0
        };
      }

      monthlyData[monthKey].avgImpressions += metric.impressions;
      monthlyData[monthKey].avgViews += metric.profileViews;
      monthlyData[monthKey].avgFollowers += metric.followers;
      monthlyData[monthKey].count += 1;
    });

    return Object.values(monthlyData).map(m => ({
      month: m.month,
      impressions: Math.round(m.avgImpressions / m.count),
      views: Math.round(m.avgViews / m.count),
      followers: Math.round(m.avgFollowers / m.count),
    }));
  };

  const getLeaderboard = () => {
    return users
      .map(u => ({
        ...u,
        totalInteractions: posts.reduce((sum, p) => {
          const interactions = p.interactedBy?.filter(i => i.uid === u.uid) || [];
          return sum + interactions.length;
        }, 0),
      }))
      .sort((a, b) => b.points - a.points)
      .slice(0, 10);
  };

  const getTodaysBirthdays = () => {
    const today = new Date();
    return users.filter(u => {
      const birthDate = new Date(u.birthday);
      return birthDate.getMonth() === today.getMonth() && birthDate.getDate() === today.getDate();
    });
  };

  const getUser = (userId) => users.find(u => u.uid === userId);

  if (loading) {
    return (
      <div style={{ minHeight: '100vh', display: 'flex', alignItems: 'center', justifyContent: 'center' }}>
        <p style={{ fontSize: '20px', color: '#667eea' }}>Loading...</p>
      </div>
    );
  }

  if (showLogin && !currentUser) {
    return (
      <div style={{
        minHeight: '100vh',
        background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
        display: 'flex',
        alignItems: 'center',
        justifyContent: 'center',
        padding: '20px',
        fontFamily: "'Segoe UI', Tahoma, Geneva, Verdana, sans-serif"
      }}>
        <div style={{
          background: 'white',
          borderRadius: '16px',
          boxShadow: '0 20px 60px rgba(0,0,0,0.3)',
          width: '100%',
          maxWidth: '420px',
          overflow: 'hidden'
        }}>
          <div style={{ background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)', padding: '40px 30px', textAlign: 'center', color: 'white' }}>
            <h1 style={{ margin: 0, fontSize: '32px', fontWeight: 'bold' }}>LinkedIn VAG</h1>
            <p style={{ margin: '8px 0 0 0', fontSize: '14px', opacity: 0.9 }}>Visibility & Accountability Group</p>
          </div>

          <div style={{ padding: '40px 30px' }}>
            {!showSignup ? (
              <>
                <h2 style={{ margin: '0 0 30px 0', fontSize: '20px', textAlign: 'center', color: '#333' }}>Sign In</h2>
                {error && (
                  <div style={{
                    background: '#fee',
                    border: '1px solid #f88',
                    color: '#c33',
                    padding: '12px',
                    borderRadius: '8px',
                    marginBottom: '20px',
                    fontSize: '13px'
                  }}>
                    {error}
                  </div>
                )}
                <input
                  type="email"
                  placeholder="Email"
                  value={email}
                  onChange={(e) => setEmail(e.target.value)}
                  style={{
                    width: '100%',
                    padding: '12px',
                    marginBottom: '15px',
                    border: '1px solid #ddd',
                    borderRadius: '8px',
                    fontSize: '14px',
                    boxSizing: 'border-box'
                  }}
                />
                <input
                  type="password"
                  placeholder="Password"
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  onKeyPress={(e) => e.key === 'Enter' && handleLogin()}
                  style={{
                    width: '100%',
                    padding: '12px',
                    marginBottom: '20px',
                    border: '1px solid #ddd',
                    borderRadius: '8px',
                    fontSize: '14px',
                    boxSizing: 'border-box'
                  }}
                />
                <button
                  onClick={handleLogin}
                  style={{
                    width: '100%',
                    padding: '12px',
                    background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
                    color: 'white',
                    border: 'none',
                    borderRadius: '8px',
                    fontSize: '16px',
                    fontWeight: 'bold',
                    cursor: 'pointer',
                    marginBottom: '15px'
                  }}
                >
                  Sign In
                </button>
                <p style={{ textAlign: 'center', margin: '20px 0 0 0', color: '#666', fontSize: '14px' }}>
                  Don't have an account?{' '}
                  <button
                    onClick={() => setShowSignup(true)}
                    style={{ background: 'none', border: 'none', color: '#667eea', cursor: 'pointer', fontWeight: 'bold', textDecoration: 'underline' }}
                  >
                    Sign up
                  </button>
                </p>
              </>
            ) : (
              <>
                <h2 style={{ margin: '0 0 25px 0', fontSize: '20px', textAlign: 'center', color: '#333' }}>Create Account</h2>
                {error && (
                  <div style={{
                    background: '#fee',
                    border: '1px solid #f88',
                    color: '#c33',
                    padding: '12px',
                    borderRadius: '8px',
                    marginBottom: '20px',
                    fontSize: '13px'
                  }}>
                    {error}
                  </div>
                )}
                <input
                  type="email"
                  placeholder="Email"
                  value={email}
                  onChange={(e) => setEmail(e.target.value)}
                  style={{
                    width: '100%',
                    padding: '12px',
                    marginBottom: '12px',
                    border: '1px solid #ddd',
                    borderRadius: '8px',
                    fontSize: '14px',
                    boxSizing: 'border-box'
                  }}
                />
                <input
                  type="password"
                  placeholder="Password (min 6 characters)"
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  style={{
                    width: '100%',
                    padding: '12px',
                    marginBottom: '12px',
                    border: '1px solid #ddd',
                    borderRadius: '8px',
                    fontSize: '14px',
                    boxSizing: 'border-box'
                  }}
                />
                <input
                  type="text"
                  placeholder="LinkedIn Name"
                  value={linkedInName}
                  onChange={(e) => setLinkedInName(e.target.value)}
                  style={{
                    width: '100%',
                    padding: '12px',
                    marginBottom: '12px',
                    border: '1px solid #ddd',
                    borderRadius: '8px',
                    fontSize: '14px',
                    boxSizing: 'border-box'
                  }}
                />
                <input
                  type="date"
                  value={birthday}
                  onChange={(e) => setBirthday(e.target.value)}
                  style={{
                    width: '100%',
                    padding: '12px',
                    marginBottom: '12px',
                    border: '1px solid #ddd',
                    borderRadius: '8px',
                    fontSize: '14px',
                    boxSizing: 'border-box'
                  }}
                />
                <textarea
                  placeholder="What do you do?"
                  value={profileBio}
                  onChange={(e) => setProfileBio(e.target.value)}
                  style={{
                    width: '100%',
                    padding: '12px',
                    marginBottom: '12px',
                    border: '1px solid #ddd',
                    borderRadius: '8px',
                    fontSize: '14px',
                    boxSizing: 'border-box',
                    resize: 'none',
                    minHeight: '60px',
                    fontFamily: 'inherit'
                  }}
                />
                <label style={{ display: 'block', marginBottom: '15px', fontSize: '13px', color: '#666' }}>
                  <input
                    type="file"
                    accept="image/*"
                    onChange={handleImageUpload}
                    style={{ marginRight: '8px' }}
                  />
                  Upload Profile Picture
                </label>
                {profileImagePreview && (
                  <div style={{ marginBottom: '15px', textAlign: 'center' }}>
                    <img src={profileImagePreview} alt="Preview" style={{ width: '80px', height: '80px', borderRadius: '50%', objectFit: 'cover' }} />
                  </div>
                )}
                <button
                  onClick={handleSignup}
                  style={{
                    width: '100%',
                    padding: '12px',
                    background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
                    color: 'white',
                    border: 'none',
                    borderRadius: '8px',
                    fontSize: '16px',
                    fontWeight: 'bold',
                    cursor: 'pointer',
                    marginBottom: '15px'
                  }}
                >
                  Create Account
                </button>
                <button
                  onClick={() => setShowSignup(false)}
                  style={{
                    width: '100%',
                    padding: '12px',
                    background: '#f0f0f0',
                    color: '#333',
                    border: 'none',
                    borderRadius: '8px',
                    fontSize: '14px',
                    cursor: 'pointer'
                  }}
                >
                  Back to Sign In
                </button>
              </>
            )}
          </div>
        </div>
      </div>
    );
  }

  const birthdays = getTodaysBirthdays();
  const leaderboard = getLeaderboard();
  const monthlyMetrics = getMonthlyMetrics();
  const badge = getBadge(currentUser.totalPosts);

  return (
    <div style={{
      minHeight: '100vh',
      background: '#f5f7fa',
      fontFamily: "'Segoe UI', Tahoma, Geneva, Verdana, sans-serif"
    }}>
      <div style={{
        background: 'white',
        borderBottom: '2px solid #e8e8e8',
        padding: '16px 40px',
        display: 'flex',
        justifyContent: 'space-between',
        alignItems: 'center',
        position: 'sticky',
        top: 0,
        zIndex: 100,
        boxShadow: '0 2px 8px rgba(0,0,0,0.05)'
      }}>
        <div style={{ display: 'flex', alignItems: 'center', gap: '30px' }}>
          <h1 style={{ margin: 0, color: '#667eea', fontSize: '26px', fontWeight: 'bold' }}>LinkedIn VAG</h1>
          <div style={{ display: 'flex', gap: '8px' }}>
            {['dashboard', 'posts', 'leaderboard', 'metrics', 'chat', 'profile'].map(page => (
              <button
                key={page}
                onClick={() => setCurrentPage(page)}
                style={{
                  padding: '10px 18px',
                  background: currentPage === page ? '#667eea' : 'transparent',
                  color: currentPage === page ? 'white' : '#666',
                  border: 'none',
                  borderRadius: '8px',
                  cursor: 'pointer',
                  fontSize: '14px',
                  fontWeight: currentPage === page ? '600' : '500',
                  transition: 'all 0.2s',
                  textTransform: 'capitalize'
                }}
              >
                {page === 'dashboard' && '📊'}
                {page === 'posts' && '📝'}
                {page === 'leaderboard' && '🏆'}
                {page === 'metrics' && '📈'}
                {page === 'chat' && '💬'}
                {page === 'profile' && '👤'}
                {' ' + page.charAt(0).toUpperCase() + page.slice(1)}
              </button>
            ))}
          </div>
        </div>
        <div style={{ display: 'flex', alignItems: 'center', gap: '20px' }}>
          <div style={{ textAlign: 'right', fontSize: '14px' }}>
            <p style={{ margin: 0, fontWeight: '600', color: '#333' }}>{currentUser.linkedInName}</p>
            <p style={{ margin: '4px 0 0 0', fontSize: '12px', color: '#999' }}>⭐ {currentUser.points} points</p>
          </div>
          <img
            src={currentUser.profileImage}
            alt="Profile"
            style={{
              width: '44px',
              height: '44px',
              borderRadius: '50%',
              objectFit: 'cover',
              border: '2px solid #667eea',
              cursor: 'pointer'
            }}
            onClick={() => setCurrentPage('profile')}
          />
          <button
            onClick={handleLogout}
            style={{
              padding: '8px 16px',
              background: '#ff6b6b',
              color: 'white',
              border: 'none',
              borderRadius: '8px',
              cursor: 'pointer',
              fontSize: '13px',
              fontWeight: '600'
            }}
          >
            Logout
          </button>
        </div>
      </div>

      <div style={{ padding: '40px', maxWidth: '1400px', margin: '0 auto' }}>
        {error && (
          <div style={{
            background: '#fee',
            border: '1px solid #f88',
            color: '#c33',
            padding: '15px',
            borderRadius: '8px',
            marginBottom: '20px',
            fontSize: '14px'
          }}>
            ✗ {error}
          </div>
        )}

        {currentPage === 'dashboard' && (
          <div>
            {birthdays.length > 0 && (
              <div style={{
                background: 'linear-gradient(135deg, #ffd700 0%, #ffed4e 100%)',
                border: '2px solid #ffc107',
                borderRadius: '12px',
                padding: '24px',
                marginBottom: '30px',
                textAlign: 'center',
                boxShadow: '0 4px 15px rgba(255, 193, 7, 0.3)'
              }}>
                <p style={{ margin: 0, fontSize: '20px', fontWeight: 'bold', color: '#333' }}>
                  🎂 Happy Birthday {birthdays.map(b => b.linkedInName).join(', ')}! 🎉
                </p>
              </div>
            )}

            <div style={{
              display: 'grid',
              gridTemplateColumns: 'repeat(auto-fit, minmax(200px, 1fr))',
              gap: '20px',
              marginBottom: '40px'
            }}>
              {[
                { label: 'Your Points', value: currentUser.points, icon: '⭐' },
                { label: 'Post Slots', value: currentUser.postSlots, icon: '📝' },
                { label: 'Posting Streak', value: getPostingStreak(currentUser.uid), icon: '🔥' },
                { label: 'Total Posts', value: currentUser.totalPosts, icon: '📊' }
              ].map((stat, i) => (
                <div
                  key={i}
                  style={{
                    background: 'white',
                    padding: '24px',
                    borderRadius: '12px',
                    boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
                    border: '1px solid #e8e8e8'
                  }}
                >
                  <p style={{ margin: '0 0 12px 0', color: '#999', fontSize: '13px', fontWeight: '600' }}>{stat.label}</p>
                  <p style={{ margin: 0, fontSize: '36px', fontWeight: 'bold', color: '#667eea' }}>{stat.icon} {stat.value}</p>
                </div>
              ))}
            </div>

            <div style={{
              background: 'white',
              padding: '28px',
              borderRadius: '12px',
              boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
              border: '1px solid #e8e8e8'
            }}>
              <h2 style={{ margin: '0 0 24px 0', fontSize: '20px', fontWeight: '600', color: '#333' }}>📲 Real-Time Activity Feed</h2>
              {posts.length === 0 ? (
                <p style={{ color: '#999', textAlign: 'center', padding: '40px 0' }}>No activity yet. Be the first to share!</p>
              ) : (
                posts.slice(0, 5).map((post, idx) => {
                  const postUser = getUser(post.uid);
                  const postBadge = getBadge(postUser?.totalPosts || 0);
                  return (
                    <div
                      key={post.id}
                      style={{
                        borderBottom: idx < 4 ? '1px solid #e8e8e8' : 'none',
                        paddingBottom: '20px',
                        marginBottom: '20px'
                      }}
                    >
                      <div style={{ display: 'flex', gap: '12px', marginBottom: '15px' }}>
                        <img
                          src={postUser?.profileImage}
                          alt=""
                          style={{
                            width: '44px',
                            height: '44px',
                            borderRadius: '50%',
                            objectFit: 'cover',
                            border: '2px solid #e8e8e8'
                          }}
                        />
                        <div style={{ flex: 1 }}>
                          <p style={{ margin: '0 0 4px 0', fontWeight: '600', fontSize: '14px', color: '#333' }}>
                            {postBadge.trophy} {postUser?.linkedInName}
                          </p>
                          <p style={{ margin: '0', fontSize: '12px', color: '#999' }}>
                            {new Date(post.createdAt).toLocaleString()}
                          </p>
                        </div>
                      </div>
                      <a
                        href={post.linkedInLink}
                        target="_blank"
                        rel="noopener noreferrer"
                        style={{
                          color: '#667eea',
                          textDecoration: 'none',
                          fontSize: '14px',
                          fontWeight: '500',
                          display: 'block',
                          marginBottom: '10px'
                        }}
                      >
                        View Post →
                      </a>
                      <div style={{
                        background: '#f9f9f9',
                        padding: '10px',
                        borderRadius: '8px',
                        marginBottom: '12px',
                        fontSize: '13px',
                        color: '#666'
                      }}>
                        👍 {post.interactions.likes} | 💬 {post.interactions.comments} | 🔄 {post.interactions.reposts}
                      </div>
                      {post.uid !== currentUser.uid && (
                        <div style={{ display: 'flex', gap: '8px' }}>
                          <button
                            onClick={() => handlePostInteraction(post.id, 'like')}
                            style={{
                              padding: '6px 12px',
                              background: '#e8f5e9',
                              color: '#2e7d32',
                              border: '1px solid #2e7d32',
                              borderRadius: '6px',
                              cursor: 'pointer',
                              fontSize: '12px',
                              fontWeight: '500'
                            }}
                          >
                            👍 Like
                          </button>
                          <button
                            onClick={() => handlePostInteraction(post.id, 'comment')}
                            style={{
                              padding: '6px 12px',
                              background: '#e3f2fd',
                              color: '#1565c0',
                              border: '1px solid #1565c0',
                              borderRadius: '6px',
                              cursor: 'pointer',
                              fontSize: '12px',
                              fontWeight: '500'
                            }}
                          >
                            💬 Comment
                          </button>
                          <button
                            onClick={() => handlePostInteraction(post.id, 'repost')}
                            style={{
                              padding: '6px 12px',
                              background: '#fff3e0',
                              color: '#e65100',
                              border: '1px solid #e65100',
                              borderRadius: '6px',
                              cursor: 'pointer',
                              fontSize: '12px',
                              fontWeight: '500'
                            }}
                          >
                            🔄 Repost
                          </button>
                        </div>
                      )}
                    </div>
                  );
                })
              )}
            </div>
          </div>
        )}

        {currentPage === 'posts' && (
          <div>
            <div style={{
              background: 'white',
              padding: '28px',
              borderRadius: '12px',
              boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
              border: '1px solid #e8e8e8',
              marginBottom: '30px'
            }}>
              <h2 style={{ margin: '0 0 20px 0', fontSize: '20px', fontWeight: '600' }}>Share Your LinkedIn Post</h2>
              <textarea
                value={newPostLink}
                onChange={(e) => setNewPostLink(e.target.value)}
                placeholder="Paste your LinkedIn post link here..."
                style={{
                  width: '100%',
                  padding: '12px',
                  border: '1px solid #ddd',
                  borderRadius: '8px',
                  marginBottom: '15px',
                  boxSizing: 'border-box',
                  fontFamily: 'inherit',
                  fontSize: '14px',
                  minHeight: '80px',
                  resize: 'none'
                }}
              />
              <div style={{ display: 'flex', gap: '15px', alignItems: 'center' }}>
                <button
                  onClick={handleCreatePost}
                  style={{
                    padding: '10px 24px',
                    background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
                    color: 'white',
                    border: 'none',
                    borderRadius: '8px',
                    cursor: 'pointer',
                    fontWeight: '600',
                    fontSize: '14px'
                  }}
                >
                  Post
                </button>
                <p style={{ margin: 0, fontSize: '13px', color: '#999' }}>
                  Slots: {currentUser.postSlots} | Points: {currentUser.points}
                </p>
              </div>
            </div>

            <div style={{
              background: 'white',
              padding: '28px',
              borderRadius: '12px',
              boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
              border: '1px solid #e8e8e8'
            }}>
              <h2 style={{ margin: '0 0 24px 0', fontSize: '20px', fontWeight: '600' }}>All Posts ({posts.length})</h2>
              {posts.length === 0 ? (
                <p style={{ color: '#999', textAlign: 'center', padding: '60px 0' }}>No posts yet.</p>
              ) : (
                posts.map(post => {
                  const postUser = getUser(post.uid);
                  const postBadge = getBadge(postUser?.totalPosts || 0);
                  return (
                    <div
                      key={post.id}
                      style={{
                        borderBottom: '1px solid #e8e8e8',
                        paddingBottom: '24px',
                        marginBottom: '24px',
                        background: post.uid === currentUser.uid ? '#f9f9f9' : 'white',
                        padding: '16px',
                        borderRadius: '8px'
                      }}
                    >
                      <div style={{ display: 'flex', gap: '12px', marginBottom: '15px' }}>
                        <img
                          src={postUser?.profileImage}
                          alt=""
                          style={{
                            width: '48px',
                            height: '48px',
                            borderRadius: '50%',
                            objectFit: 'cover',
                            border: '2px solid #e8e8e8'
                          }}
                        />
                        <div style={{ flex: 1 }}>
                          <p style={{ margin: '0 0 4px 0', fontWeight: '600', fontSize: '15px', color: '#333' }}>
                            {postBadge.trophy} {postUser?.linkedInName}
                          </p>
                          <p style={{ margin: '0', fontSize: '12px', color: '#999' }}>
                            {new Date(post.createdAt).toLocaleString()}
                          </p>
                        </div>
                      </div>
                      <a
                        href={post.linkedInLink}
                        target="_blank"
                        rel="noopener noreferrer"
                        style={{
                          color: '#667eea',
                          textDecoration: 'none',
                          fontSize: '14px',
                          fontWeight: '500',
                          display: 'block',
                          marginBottom: '15px'
                        }}
                      >
                        View LinkedIn Post →
                      </a>
                      <div style={{
                        background: '#f5f5f5',
                        padding: '12px',
                        borderRadius: '8px',
                        marginBottom: '15px',
                        fontSize: '13px'
                      }}>
                        <strong style={{ color: '#333' }}>Interactions:</strong>
                        <p style={{ margin: '8px 0 0 0', color: '#666' }}>
                          👍 {post.interactions.likes} likes | 💬 {post.interactions.comments} comments | 🔄 {post.interactions.reposts} reposts
                        </p>
                        {post.interactedBy && post.interactedBy.length > 0 && (
                          <div style={{ marginTop: '8px', fontSize: '12px', color: '#999' }}>
                            {post.interactedBy.map((int, i) => (
                              <div key={i}>{getUser(int.uid)?.linkedInName} {int.type}ed</div>
                            ))}
                          </div>
                        )}
                      </div>
                      {post.uid !== currentUser.uid && (
                        <div style={{ display: 'flex', gap: '8px' }}>
                          <button
                            onClick={() => handlePostInteraction(post.id, 'like')}
                            style={{
                              padding: '6px 12px',
                              background: '#e8f5e9',
                              color: '#2e7d32',
                              border: '1px solid #2e7d32',
                              borderRadius: '6px',
                              cursor: 'pointer',
                              fontSize: '12px',
                              fontWeight: '500'
                            }}
                          >
                            👍 Like
                          </button>
                          <button
                            onClick={() => handlePostInteraction(post.id, 'comment')}
                            style={{
                              padding: '6px 12px',
                              background: '#e3f2fd',
                              color: '#1565c0',
                              border: '1px solid #1565c0',
                              borderRadius: '6px',
                              cursor: 'pointer',
                              fontSize: '12px',
                              fontWeight: '500'
                            }}
                          >
                            💬 Comment
                          </button>
                          <button
                            onClick={() => handlePostInteraction(post.id, 'repost')}
                            style={{
                              padding: '6px 12px',
                              background: '#fff3e0',
                              color: '#e65100',
                              border: '1px solid #e65100',
                              borderRadius: '6px',
                              cursor: 'pointer',
                              fontSize: '12px',
                              fontWeight: '500'
                            }}
                          >
                            🔄 Repost
                          </button>
                        </div>
                      )}
                    </div>
                  );
                })
              )}
            </div>
          </div>
        )}

        {currentPage === 'leaderboard' && (
          <div style={{
            background: 'white',
            padding: '28px',
            borderRadius: '12px',
            boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
            border: '1px solid #e8e8e8'
          }}>
            <h2 style={{ margin: '0 0 24px 0', fontSize: '20px', fontWeight: '600' }}>🏆 Weekly Leaderboard</h2>
            <div style={{ overflowX: 'auto' }}>
              <table style={{ width: '100%', borderCollapse: 'collapse' }}>
                <thead>
                  <tr style={{ borderBottom: '2px solid #667eea' }}>
                    <th style={{ textAlign: 'left', padding: '14px', fontSize: '13px', fontWeight: '600', color: '#666' }}>Rank</th>
                    <th style={{ textAlign: 'left', padding: '14px', fontSize: '13px', fontWeight: '600', color: '#666' }}>Member</th>
                    <th style={{ textAlign: 'center', padding: '14px', fontSize: '13px', fontWeight: '600', color: '#666' }}>Badge</th>
                    <th style={{ textAlign: 'center', padding: '14px', fontSize: '13px', fontWeight: '600', color: '#666' }}>Posts</th>
                    <th style={{ textAlign: 'center', padding: '14px', fontSize: '13px', fontWeight: '600', color: '#666' }}>Points</th>
                    <th style={{ textAlign: 'center', padding: '14px', fontSize: '13px', fontWeight: '600', color: '#666' }}>Interactions</th>
                  </tr>
                </thead>
                <tbody>
                  {leaderboard.map((user, index) => {
                    const userBadge = getBadge(user.totalPosts);
                    const isCurrentUser = currentUser.uid === user.uid;
                    return (
                      <tr
                        key={user.uid}
                        style={{
                          borderBottom: '1px solid #f0f0f0',
                          background: isCurrentUser ? '#f0f4ff' : 'white'
                        }}
                      >
                        <td style={{ padding: '14px', fontWeight: 'bold', fontSize: '16px', color: index < 3 ? '#ffc107' : '#333' }}>
                          {index === 0 ? '🥇' : index === 1 ? '🥈' : index === 2 ? '🥉' : `#${index + 1}`}
                        </td>
                        <td style={{ padding: '14px', display: 'flex', alignItems: 'center', gap: '10px' }}>
                          <img
                            src={user.profileImage}
                            alt=""
                            style={{
                              width: '36px',
                              height: '36px',
                              borderRadius: '50%',
                              objectFit: 'cover',
                              border: '2px solid #e8e8e8'
                            }}
                          />
                          <span style={{ fontWeight: isCurrentUser ? '600' : '500' }}>{user.linkedInName}</span>
                        </td>
                        <td style={{ textAlign: 'center', padding: '14px', fontSize: '18px' }}>{userBadge.trophy}</td>
                        <td style={{ textAlign: 'center', padding: '14px', fontWeight: '500', color: '#333' }}>{user.totalPosts}</td>
                        <td style={{ textAlign: 'center', padding: '14px', fontWeight: '600', color: '#667eea' }}>{user.points}</td>
                        <td style={{ textAlign: 'center', padding: '14px', color: '#666' }}>{user.totalInteractions}</td>
                      </tr>
                    );
                  })}
                </tbody>
              </table>
            </div>
          </div>
        )}

        {currentPage === 'metrics' && (
          <div>
            <div style={{
              background: 'white',
              padding: '28px',
              borderRadius: '12px',
              boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
              border: '1px solid #e8e8e8',
              marginBottom: '30px'
            }}>
              <h2 style={{ margin: '0 0 24px 0', fontSize: '20px', fontWeight: '600' }}>📊 Log Daily LinkedIn Metrics</h2>
              <div style={{ display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(150px, 1fr))', gap: '15px', marginBottom: '20px' }}>
                <div>
                  <label style={{ display: 'block', fontSize: '12px', color: '#999', marginBottom: '6px', fontWeight: '600' }}>Impressions</label>
                  <input
                    type="number"
                    value={metricsForm.impressions}
                    onChange={(e) => setMetricsForm({ ...metricsForm, impressions: e.target.value })}
                    placeholder="e.g., 1500"
                    style={{
                      width: '100%',
                      padding: '10px',
                      border: '1px solid #ddd',
                      borderRadius: '8px',
                      fontSize: '14px',
                      boxSizing: 'border-box'
                    }}
                  />
                </div>
                <div>
                  <label style={{ display: 'block', fontSize: '12px', color: '#999', marginBottom: '6px', fontWeight: '600' }}>Profile Views</label>
                  <input
                    type="number"
                    value={metricsForm.profileViews}
                    onChange={(e) => setMetricsForm({ ...metricsForm, profileViews: e.target.value })}
                    placeholder="e.g., 45"
                    style={{
                      width: '100%',
                      padding: '10px',
                      border: '1px solid #ddd',
                      borderRadius: '8px',
                      fontSize: '14px',
                      boxSizing: 'border-box'
                    }}
                  />
                </div>
                <div>
                  <label style={{ display: 'block', fontSize: '12px', color: '#999', marginBottom: '6px', fontWeight: '600' }}>Followers</label>
                  <input
                    type="number"
                    value={metricsForm.followers}
                    onChange={(e) => setMetricsForm({ ...metricsForm, followers: e.target.value })}
                    placeholder="e.g., 2340"
                    style={{
                      width: '100%',
                      padding: '10px',
                      border: '1px solid #ddd',
                      borderRadius: '8px',
                      fontSize: '14px',
                      boxSizing: 'border-box'
                    }}
                  />
                </div>
              </div>
              <button
                onClick={handleAddMetric}
                style={{
                  padding: '10px 24px',
                  background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
                  color: 'white',
                  border: 'none',
                  borderRadius: '8px',
                  cursor: 'pointer',
                  fontWeight: '600',
                  fontSize: '14px'
                }}
              >
                Log Today's Metrics
              </button>
            </div>

            {monthlyMetrics.length > 0 && (
              <div style={{
                background: 'white',
                padding: '28px',
                borderRadius: '12px',
                boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
                border: '1px solid #e8e8e8'
              }}>
                <h2 style={{ margin: '0 0 24px 0', fontSize: '20px', fontWeight: '600' }}>📈 Monthly Progress</h2>
                <ResponsiveContainer width="100%" height={350}>
                  <ComposedChart data={monthlyMetrics}>
                    <CartesianGrid strokeDasharray="3 3" />
                    <XAxis dataKey="month" />
                    <YAxis />
                    <Tooltip />
                    <Legend />
                    <Line type="monotone" dataKey="impressions" stroke="#667eea" strokeWidth={2} />
                    <Line type="monotone" dataKey="views" stroke="#764ba2" strokeWidth={2} />
                    <Bar dataKey="followers" fill="#ffc107" />
                  </ComposedChart>
                </ResponsiveContainer>
              </div>
            )}
          </div>
        )}

        {currentPage === 'chat' && (
          <div style={{
            background: 'white',
            padding: '28px',
            borderRadius: '12px',
            boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
            border: '1px solid #e8e8e8',
            height: '650px',
            display: 'flex',
            flexDirection: 'column'
          }}>
            <h2 style={{ margin: '0 0 20px 0', fontSize: '20px', fontWeight: '600' }}>💬 Group Chat</h2>
            <div style={{
              flex: 1,
              overflowY: 'auto',
              marginBottom: '20px',
              paddingRight: '10px'
            }}>
              {messages.length === 0 ? (
                <p style={{ color: '#999', textAlign: 'center', paddingTop: '100px' }}>No messages yet. Start the conversation!</p>
              ) : (
                messages.map(msg => {
                  const msgUser = getUser(msg.uid);
                  return (
                    <div key={msg.id} style={{ marginBottom: '20px', display: 'flex', gap: '12px' }}>
                      <img
                        src={msgUser?.profileImage}
                        alt=""
                        style={{
                          width: '36px',
                          height: '36px',
                          borderRadius: '50%',
                          objectFit: 'cover',
                          flexShrink: 0,
                          border: '2px solid #e8e8e8'
                        }}
                      />
                      <div style={{ flex: 1 }}>
                        <p style={{
                          margin: '0 0 4px 0',
                          fontWeight: '600',
                          fontSize: '13px',
                          color: '#333'
                        }}>
                          {msgUser?.linkedInName}
                          <span style={{ fontWeight: 'normal', color: '#999', marginLeft: '8px', fontSize: '11px' }}>
                            {new Date(msg.timestamp).toLocaleTimeString()}
                          </span>
                        </p>
                        <p style={{ margin: 0, fontSize: '14px', color: '#555', lineHeight: '1.4' }}>{msg.content}</p>
                      </div>
                    </div>
                  );
                })
              )}
            </div>
            <div style={{ display: 'flex', gap: '10px' }}>
              <input
                type="text"
                placeholder="Type a message..."
                value={newMessage}
                onChange={(e) => setNewMessage(e.target.value)}
                onKeyPress={(e) => {
                  if (e.key === 'Enter' && newMessage.trim()) {
                    addDoc(collection(db, 'messages'), {
                      uid: currentUser.uid,
                      linkedInName: currentUser.linkedInName,
                      profileImage: currentUser.profileImage,
                      content: newMessage,
                      timestamp: new Date().toISOString()
                    });
                    setNewMessage('');
                  }
                }}
                style={{
                  flex: 1,
                  padding: '12px',
                  border: '1px solid #ddd',
                  borderRadius: '8px',
                  fontSize: '14px',
                  boxSizing: 'border-box'
                }}
              />
              <button
                onClick={async () => {
                  if (newMessage.trim()) {
                    await addDoc(collection(db, 'messages'), {
                      uid: currentUser.uid,
                      linkedInName: currentUser.linkedInName,
                      profileImage: currentUser.profileImage,
                      content: newMessage,
                      timestamp: new Date().toISOString()
                    });
                    setNewMessage('');
                  }
                }}
                style={{
                  padding: '10px 24px',
                  background: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
                  color: 'white',
                  border: 'none',
                  borderRadius: '8px',
                  cursor: 'pointer',
                  fontWeight: '600',
                  fontSize: '14px'
                }}
              >
                Send
              </button>
            </div>
          </div>
        )}

        {currentPage === 'profile' && (
          <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '30px' }}>
            <div style={{
              background: 'white',
              padding: '32px',
              borderRadius: '12px',
              boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
              border: '1px solid #e8e8e8',
              textAlign: 'center'
            }}>
              <h2 style={{ margin: '0 0 24px 0', fontSize: '20px', fontWeight: '600', color: '#333' }}>Your Profile</h2>
              <img
                src={currentUser.profileImage}
                alt="Profile"
                style={{
                  width: '120px',
                  height: '120px',
                  borderRadius: '50%',
                  objectFit: 'cover',
                  marginBottom: '20px',
                  border: '4px solid #667eea',
                  display: 'block',
                  margin: '0 auto 20px'
                }}
              />
              <p style={{ margin: '0 0 8px 0', fontSize: '22px', fontWeight: 'bold', color: '#333' }}>{currentUser.linkedInName}</p>
              <p style={{ margin: '0 0 16px 0', fontSize: '14px', color: '#999' }}>{currentUser.email}</p>
              
              <div style={{
                background: '#f9f9f9',
                padding: '16px',
                borderRadius: '8px',
                marginBottom: '16px',
                fontSize: '14px',
                color: '#666',
                lineHeight: '1.6'
              }}>
                <p style={{ margin: '0 0 8px 0', fontSize: '12px', color: '#999', fontWeight: '600' }}>ABOUT</p>
                {currentUser.profileBio}
              </div>

              <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '10px', marginBottom: '16px' }}>
                <div style={{ background: '#f9f9f9', padding: '12px', borderRadius: '8px' }}>
                  <p style={{ margin: '0 0 6px 0', fontSize: '12px', color: '#999' }}>Birthday</p>
                  <p style={{ margin: 0, fontSize: '14px', fontWeight: '600', color: '#333' }}>
                    {new Date(currentUser.birthday).toLocaleDateString('en-US', { month: 'short', day: 'numeric' })}
                  </p>
                </div>
                <div style={{ background: '#f9f9f9', padding: '12px', borderRadius: '8px' }}>
                  <p style={{ margin: '0 0 6px 0', fontSize: '12px', color: '#999' }}>Member Since</p>
                  <p style={{ margin: 0, fontSize: '14px', fontWeight: '600', color: '#333' }}>
                    {new Date(currentUser.createdAt).toLocaleDateString('en-US', { month: 'short', year: '2-digit' })}
                  </p>
                </div>
              </div>

              <div style={{
                background: badge.color,
                color: 'white',
                padding: '20px',
                borderRadius: '8px',
                textAlign: 'center'
              }}>
                <p style={{ margin: '0 0 8px 0', fontSize: '12px', opacity: 0.9 }}>CURRENT BADGE</p>
                <p style={{ margin: 0, fontSize: '32px' }}>{badge.trophy}</p>
                <p style={{ margin: '8px 0 0 0', fontSize: '14px', fontWeight: '600' }}>{badge.name}</p>
              </div>
            </div>

            <div>
              <div style={{
                background: 'white',
                padding: '24px',
                borderRadius: '12px',
                boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
                border: '1px solid #e8e8e8',
                marginBottom: '20px'
              }}>
                <h3 style={{ margin: '0 0 20px 0', fontSize: '16px', fontWeight: '600', color: '#333' }}>📊 Monthly Metrics</h3>
                <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '12px' }}>
                  {[
                    { label: 'Likes', value: currentUser.monthlyMetrics.likes, icon: '👍' },
                    { label: 'Comments', value: currentUser.monthlyMetrics.comments, icon: '💬' },
                    { label: 'Reposts', value: currentUser.monthlyMetrics.reposts, icon: '🔄' },
                    { label: 'Points', value: currentUser.monthlyMetrics.points, icon: '⭐' }
                  ].map((m, i) => (
                    <div key={i} style={{
                      background: '#f9f9f9',
                      padding: '12px',
                      borderRadius: '8px',
                      textAlign: 'center'
                    }}>
                      <p style={{ margin: '0 0 6px 0', fontSize: '12px', color: '#999' }}>{m.label}</p>
                      <p style={{ margin: 0, fontSize: '20px', fontWeight: 'bold', color: '#667eea' }}>{m.icon} {m.value}</p>
                    </div>
                  ))}
                </div>
              </div>

              <div style={{
                background: 'white',
                padding: '24px',
                borderRadius: '12px',
                boxShadow: '0 2px 8px rgba(0,0,0,0.08)',
                border: '1px solid #e8e8e8'
              }}>
                <h3 style={{ margin: '0 0 20px 0', fontSize: '16px', fontWeight: '600', color: '#333' }}>📈 Annual Metrics</h3>
                <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '12px' }}>
                  {[
                    { label: 'Likes', value: currentUser.annualMetrics.likes, icon: '👍' },
                    { label: 'Comments', value: currentUser.annualMetrics.comments, icon: '💬' },
                    { label: 'Reposts', value: currentUser.annualMetrics.reposts, icon: '🔄' },
                    { label: 'Points', value: currentUser.annualMetrics.points, icon: '⭐' }
                  ].map((m, i) => (
                    <div key={i} style={{
                      background: '#f9f9f9',
                      padding: '12px',
                      borderRadius: '8px',
                      textAlign: 'center'
                    }}>
                      <p style={{ margin: '0 0 6px 0', fontSize: '12px', color: '#999' }}>{m.label}</p>
                      <p style={{ margin: 0, fontSize: '20px', fontWeight: 'bold', color: '#667eea' }}>{m.icon} {m.value}</p>
                    </div>
                  ))}
                </div>
              </div>
            </div>
          </div>
        )}
      </div>
    </div>
  );
};

export default VAGPlatformFirebase;

---

# FILE 2: netlify.toml
# Copy everything below and paste it into netlify.toml

[build]
  command = "npm run build"
  publish = "build"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    X-XSS-Protection = "1; mode=block"
    Referrer-Policy = "strict-origin-when-cross-origin"

---

# FILE 3: .env.example
# Copy everything below and paste it into .env.example

REACT_APP_FIREBASE_API_KEY=AIzaSyBmtChys0s7UsJDCIQKJlDJwqN7ThWOlgY
REACT_APP_FIREBASE_AUTH_DOMAIN=linkedin-vag.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=linkedin-vag
REACT_APP_FIREBASE_STORAGE_BUCKET=linkedin-vag.firebasestorage.app
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=894288839888
REACT_APP_FIREBASE_APP_ID=1:894288839888:web:72f546f7b667f00a07cad5

---

# FILE 4: .gitignore
# Copy everything below and paste it into .gitignore

node_modules
/.pnp
.pnp.js

/coverage

/build
/dist

.env
.env.local
.env.development.local
.env.test.local
.env.production.local

npm-debug.log*
yarn-debug.log*
yarn-error.log*
lerna-debug.log*

.vscode
.idea
*.swp
*.swo
*~
.DS_Store

Thumbs.db
.DS_Store

---

# DONE!

That's all 4 files you need. Copy each section above into the right file and you're ready to deploy!
