"use client";

import { useEffect, useState } from "react";

interface GitHubUser {
  login: string;
  name: string;
  avatar_url: string;
  bio: string;
  html_url: string;
  public_repos: number;
  followers: number;
  following: number;
  location: string;
  company: string;
}

export default function GithubProfile() {
  const username = "octocat"; // Change to your GitHub username

  const [user, setUser] = useState<GitHubUser | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch(`https://api.github.com/users/${username}`)
      .then((res) => res.json())
      .then((data) => {
        setUser(data);
        setLoading(false);
      });
  }, []);

  if (loading) {
    return (
      <section className="flex justify-center py-20">
        <div className="text-white text-xl animate-pulse">
          Loading GitHub Profile...
        </div>
      </section>
    );
  }

  if (!user) return null;

  return (
    <section className="bg-[#09090B] py-20 px-6">
      <div className="max-w-5xl mx-auto">

        <h2 className="text-5xl font-bold text-center text-white mb-12">
          GitHub Profile
        </h2>

        <div className="bg-zinc-900 rounded-3xl border border-zinc-800 p-10 shadow-2xl">

          <div className="flex flex-col md:flex-row items-center gap-8">

            <img
              src={user.avatar_url}
              alt={user.name}
              className="w-40 h-40 rounded-full border-4 border-blue-500"
            />

            <div className="flex-1">

              <h3 className="text-4xl font-bold text-white">
                {user.name}
              </h3>

              <p className="text-zinc-400 mt-2">
                @{user.login}
              </p>

              <p className="mt-5 text-zinc-300 leading-8">
                {user.bio}
              </p>

              <div className="grid grid-cols-3 gap-5 mt-8">

                <div className="bg-zinc-800 rounded-xl p-5 text-center">
                  <h4 className="text-blue-400 text-3xl font-bold">
                    {user.public_repos}
                  </h4>
                  <p className="text-zinc-400">
                    Repositories
                  </p>
                </div>

                <div className="bg-zinc-800 rounded-xl p-5 text-center">
                  <h4 className="text-blue-400 text-3xl font-bold">
                    {user.followers}
                  </h4>
                  <p className="text-zinc-400">
                    Followers
                  </p>
                </div>

                <div className="bg-zinc-800 rounded-xl p-5 text-center">
                  <h4 className="text-blue-400 text-3xl font-bold">
                    {user.following}
                  </h4>
                  <p className="text-zinc-400">
                    Following
                  </p>
                </div>

              </div>

              <div className="mt-8 flex flex-wrap gap-4">

                <span className="bg-zinc-800 px-4 py-2 rounded-full text-zinc-300">
                  📍 {user.location || "Unknown"}
                </span>

                <span className="bg-zinc-800 px-4 py-2 rounded-full text-zinc-300">
                  💼 {user.company || "Freelancer"}
                </span>

              </div>

              <a
                href={user.html_url}
                target="_blank"
                className="inline-block mt-8 bg-blue-600 hover:bg-blue-700 transition px-8 py-4 rounded-xl text-white font-semibold"
              >
                Visit GitHub →
              </a>

            </div>

          </div>

        </div>

      </div>
    </section>
  );
}
